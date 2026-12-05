---
title: "Filogenómica y árbol del gen nodC en un HPC"
layout: page
---

En esta práctica vamos a trabajar en un **HPC** (un clúster de computadoras) con 10 genomas de rizobios y bacterias relacionadas. Vamos a:
1. Descargar los genomas del NCBI.
2. Construir las bases de datos de anvi'o y un pangenoma.
3. Buscar el gen ***nodC*** en cada genoma y hacer un árbol solo con ese gen.
4. Hacer un árbol con los genes del ***core*** (los genes compartidos por todos los genomas).
5. Calcular el **ANI** entre todos los genomas.

*nodC* codifica una enzima necesaria para producir los factores Nod, las señales que los rizobios usan para iniciar la simbiosis con las leguminosas. Normalmente está en un plásmido simbiótico, y los plásmidos pueden pasar de una bacteria a otra. Por eso, al final vamos a comparar el árbol de *nodC* con el árbol del *core*: ¿cuentan la misma historia?

# 0. Cómo se trabaja en un HPC
Cuando entran al HPC llegan a un **nodo de acceso** (*login node*). Ese nodo se comparte con todos los usuarios, así que **no deben correr análisis ahí**. Los análisis se escriben en un **script** y se envían a una cola con [SLURM](https://slurm.schedmd.com/), que los manda a correr en un **nodo de cómputo** cuando hay espacio.

Cada script empieza con unas líneas `#SBATCH` que le dicen a SLURM qué necesita el trabajo:

```bash
#!/bin/bash
#SBATCH --job-name=nombre       # nombre del trabajo
#SBATCH --output=nombre.log     # archivo donde queda todo lo que imprime el script
#SBATCH --partition=dribe       # partición (grupo de nodos) donde corre
#SBATCH --ntasks=1              # número de tareas
#SBATCH --cpus-per-task=8       # número de CPUs (hilos) para la tarea
#SBATCH --time=72:00:00         # tiempo máximo (horas:minutos:segundos)
```

Los comandos de SLURM que vamos a usar:
- `sbatch script.slurm`: envía el script a la cola.
- `squeue -u $USER`: muestra sus trabajos en la cola. `PD` significa en espera y `R` corriendo. Cuando el trabajo ya no aparece, terminó.
- `scancel NUMERO`: cancela un trabajo (el número lo da `sbatch` o `squeue`).

En el HPC los programas no se instalan con conda, sino que se cargan como **módulos**:
- `module avail`: muestra los módulos disponibles.
- `module load NOMBRE`: carga un módulo.

Revisen que los módulos que usamos en los scripts existan con `module avail`. Si alguno tiene otra versión, cambien el nombre en el script.

# 1. Preparar la carpeta de trabajo
Todos los scripts se envían desde la misma carpeta. SLURM corre cada trabajo en la carpeta desde donde se envió, por eso los scripts no necesitan `cd`.

```bash
mkdir -p ~/Taller_GenBac
cd ~/Taller_GenBac
```

Copien a su carpeta el archivo con las secuencias de NodC de UniProt (lo usaremos en el paso 4):

```bash
cp /home/bradd.mendoza/Taller_GenBac/nodC_uniprot.faa .
grep -c ">" nodC_uniprot.faa
```

Ahora hagan la lista de genomas con nano:

```bash
nano genomas.txt
```
Copien y peguen estas líneas, guarden con `Ctrl + O` y `Enter`, y salgan con `Ctrl + X`:

```text
GCF_003240565.2 A_tumorigenes_1078
GCF_007000325.2 A_rhododendri_rho62
GCF_003240585.1 A_tubonensis_CCBAU85046
GCF_000330885.1 R_tropici_CIAT899
GCF_003627755.1 M_jaguaris_CCGE525
GCF_030272695.1 M_calliandrae_CCGE524
GCF_005862305.2 R_indicum_JKLM12A2
GCF_000092045.1 R_etli_CFN42
GCF_017352135.1 R_lentis_BLR27
GCF_037023865.1 E_meliloti_MABNR56
```
La primera columna es el número de acceso del NCBI y la segunda el nombre que le vamos a dar a cada genoma. Los nombres solo llevan letras, números y `_`, porque anvi'o no acepta puntos, guiones ni espacios.

Los genomas son de los géneros *Rhizobium* (R), *Arminella* (A) y *Martinezella* (M). Los dos últimos son géneros nuevos que se separaron de *Rhizobium*. *Ensifer meliloti* (E) es de otro género de la misma familia y nos va a servir como **grupo externo** para enraizar los árboles.

# 2. Descargar los genomas
Para descargar usamos `datasets`, el programa del NCBI. Como no necesita instalación, lo descargamos directamente.

Escriban el script con nano:

```bash
nano 1_descarga.slurm
```

```bash
#!/bin/bash
#SBATCH --job-name=descarga
#SBATCH --output=1_descarga.log
#SBATCH --partition=dribe
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=72:00:00

# Descargar el programa datasets del NCBI y darle permiso para ejecutarse
curl -o datasets 'https://ftp.ncbi.nlm.nih.gov/pub/datasets/command-line/v2/linux-amd64/datasets'
chmod +x datasets

# datasets necesita un archivo con solo los números de acceso (la primera columna)
cut -d ' ' -f 1 genomas.txt > accesiones.txt

# Descargar los genomas: datasets los guarda en ncbi_dataset.zip
./datasets download genome accession --inputfile accesiones.txt
unzip -o ncbi_dataset.zip

# Copiar cada genoma a GENOMAS/ con el nombre de la segunda columna
mkdir -p GENOMAS
while read acc nombre; do
  cp ncbi_dataset/data/${acc}/*_genomic.fna GENOMAS/${nombre}.fasta
done < genomas.txt

ls GENOMAS
```

Envíen el script y revisen la cola:

```bash
sbatch 1_descarga.slurm
squeue -u $USER
```

Cuando termine, revisen el log y la carpeta de genomas. Deben ver 10 archivos `.fasta`:

```bash
cat 1_descarga.log
ls GENOMAS
```

Si tienen genomas propios (por ejemplo, los que ensamblaron en la práctica de [control de calidad y ensamblaje]({% post_url 2024-08-21-Control-de-calidad-y-ensamblaje %})), pueden copiarlos a `GENOMAS/` con la extensión `.fasta`. Se van a incluir solos en todos los pasos siguientes.

# 3. Bases de datos de anvi'o y pangenoma
Para cada genoma vamos a:
- `anvi-script-reformat-fasta`: simplificar los nombres de los contigs y eliminar los menores de 1000 pb (`-l 1000`).
- `anvi-gen-contigs-database`: crear la base de datos del genoma. Aquí anvi'o predice los genes con Prodigal.
- `anvi-run-hmms`: buscar los genes marcadores de copia única.

Para el loop sacamos el nombre de cada genoma con `basename`: `basename -s .fasta GENOMAS/*.fasta` le quita la carpeta y la extensión a cada archivo, y `GENOMAS/R_etli_CFN42.fasta` queda como `R_etli_CFN42`.

Después hacemos el archivo de genomas, el *storage* y el pangenoma, igual que en la práctica de [pangenómica]({% post_url 2024-09-21-Pangenómica %}).

```bash
nano 2_pangenoma.slurm
```

```bash
#!/bin/bash
#SBATCH --job-name=pangenoma
#SBATCH --output=2_pangenoma.log
#SBATCH --partition=dribe
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --time=72:00:00

module load miniconda/anvio-8.0
module load mcl/14.137
module load muscle/3.8.31

mkdir -p CONTIGS-DBs

for i in $(basename -s .fasta GENOMAS/*.fasta); do
  anvi-script-reformat-fasta GENOMAS/${i}.fasta -o CONTIGS-DBs/${i}.fa -l 1000 --simplify-names --seq-type NT
  anvi-gen-contigs-database -f CONTIGS-DBs/${i}.fa -o CONTIGS-DBs/${i}.db -n ${i} -T 8
  anvi-run-hmms -c CONTIGS-DBs/${i}.db -T 8
done

# Archivo con el nombre y la ruta de cada base de datos
anvi-script-gen-genomes-file --input-dir CONTIGS-DBs/ -o external-genomes.txt

# Guardar los genes de todos los genomas en una sola base de datos
anvi-gen-genomes-storage -e external-genomes.txt -o RIZOBIOS-GENOMES.db

# Pangenoma
anvi-pan-genome -g RIZOBIOS-GENOMES.db \
                --project-name RIZOBIOS \
                --output-dir PAN \
                --num-threads 8 \
                --mcl-inflation 2
```
- `--mcl-inflation 2`: controla qué tan finos son los grupos de genes (*gene clusters*). Con valores bajos, como 2, se forman grupos más grandes. Esto conviene cuando los genomas son de especies y géneros distintos, como aquí. En pangenómica usamos 10 porque los genomas eran de especies muy cercanas.

```bash
sbatch 2_pangenoma.slurm
squeue -u $USER
```

Cuando termine:

```bash
tail 2_pangenoma.log
cat external-genomes.txt
ls PAN
```

# 4. Árbol del gen nodC
Para encontrar *nodC* en nuestros genomas vamos a construir un **modelo HMM**. El modelo resume las secuencias de NodC de UniProt: qué aminoácido es típico en cada posición y qué tanto varía. Luego buscamos con ese modelo en las proteínas de cada genoma.

Los pasos son:
1. **Limpiar** las secuencias de UniProt: eliminar las que tienen letras de aminoácidos ambiguos o raros (B, J, O, U, X, Z), que pueden dar problemas al alinear.
2. **Alinear** las secuencias con MAFFT y **recortar** el alineamiento con trimAl.
3. **Construir el HMM** con `hmmbuild`.
4. Para cada genoma: sacar sus proteínas de la base de datos de anvi'o (`anvi-get-sequences-for-gene-calls`), buscar con el HMM (`hmmsearch`) y quedarse con el **mejor hit**.
5. Juntar los *nodC* de todos los genomas, alinearlos y hacer el árbol con IQ-TREE.

Algunos detalles del script:
- `seqkit seq -w 0` escribe cada secuencia en una sola línea, y `paste - -` pone el encabezado y la secuencia en la misma línea, separados por un tabulador. Así `grep -v` puede eliminar las secuencias que tienen alguna de esas letras después del tabulador. Al final, `tr '\t' '\n'` las devuelve a dos líneas.
- `hmmsearch --tblout` guarda una tabla con un hit por línea. La columna 1 es el nombre de la proteína, la 5 el *E-value* y la 6 el *score*.
- `sort -k6,6nr` ordena los hits por *score*, de mayor a menor, y `head -1` se queda con el mejor. `tr -s ' '` junta los espacios repetidos para que `cut` pueda separar las columnas. Esa línea la guardamos en la variable `linea`, y de ahí sacamos con `cut` el nombre de la proteína (`mejor`) y las columnas para el resumen.
- `sed "s/>.*/>${i}/"` cambia el encabezado de la secuencia por el nombre del genoma, para que el árbol muestre los nombres de los genomas.

```bash
nano 3_nodC.slurm
```

```bash
#!/bin/bash
#SBATCH --job-name=nodC
#SBATCH --output=3_nodC.log
#SBATCH --partition=dribe
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --time=72:00:00

module load miniconda/anvio-8.0
module load mafft/7.397
module load miniconda/trimal
module load miniconda/iqtree
module load seqkit/0.7.1

mkdir -p NODC PROTEINAS NODC/busqueda NODC/hits

### 1) Limpiar las secuencias de UniProt
seqkit seq -w 0 nodC_uniprot.faa | paste - - | grep -v -P "\t.*[BJOUXZ]" | tr '\t' '\n' > NODC/nodC_limpio.faa
echo "Secuencias de UniProt: $(grep -c '>' nodC_uniprot.faa)"
echo "Secuencias después de limpiar: $(grep -c '>' NODC/nodC_limpio.faa)"

### 2) Alinear y recortar
mafft --auto --thread 8 NODC/nodC_limpio.faa > NODC/nodC_aln.faa
trimal -in NODC/nodC_aln.faa -out NODC/nodC_aln_trim.faa -automated1

### 3) Construir el modelo HMM
hmmbuild NODC/nodC.hmm NODC/nodC_aln_trim.faa

### 4) Buscar nodC en cada genoma
echo "genoma proteina evalue score" > NODC/resumen.txt

for i in $(basename -s .db CONTIGS-DBs/*.db); do
  # Proteínas del genoma
  anvi-get-sequences-for-gene-calls -c CONTIGS-DBs/${i}.db --get-aa-sequences -o PROTEINAS/${i}.faa
  # Búsqueda con el HMM
  hmmsearch --cpu 8 --max --tblout NODC/busqueda/${i}.tbl NODC/nodC.hmm PROTEINAS/${i}.faa > NODC/busqueda/${i}.out
  # Mejor hit: la línea con el score más alto
  linea=$(grep -v "^#" NODC/busqueda/${i}.tbl | sort -k6,6nr | head -1 | tr -s ' ')
  echo "${i} $(echo ${linea} | cut -d ' ' -f 1,5,6)" >> NODC/resumen.txt
  mejor=$(echo ${linea} | cut -d ' ' -f 1)
  # Sacar la secuencia del mejor hit y ponerle el nombre del genoma
  seqkit grep -p ${mejor} PROTEINAS/${i}.faa | sed "s/>.*/>${i}/" > NODC/hits/${i}.faa
done

cat NODC/resumen.txt

### 5) Árbol de nodC
cat NODC/hits/*.faa > NODC/nodC_genomas.faa
mafft --auto NODC/nodC_genomas.faa > NODC/nodC_genomas_aln.faa
trimal -in NODC/nodC_genomas_aln.faa -out NODC/nodC_genomas_trim.faa -automated1
iqtree2 -s NODC/nodC_genomas_trim.faa -m MFP -B 1000 -T 8 --prefix NODC/arbol_nodC
```

```bash
sbatch 3_nodC.slurm
squeue -u $USER
```

Si en el log aparece `iqtree2: command not found`, revisen cómo se llama el programa en el módulo: después de `module load miniconda/iqtree`, prueben `which iqtree iqtree2 iqtree3`, y cambien `iqtree2` en el script por el que exista.

Cuando termine, revisen el resumen:

```bash
cat NODC/resumen.txt
grep ">" NODC/nodC_genomas.faa
```

**¡Ojo!** El script siempre se queda con el mejor hit, aunque el genoma no tenga *nodC*. NodC pertenece a una familia grande de glicosiltransferasas, junto con la celulosa sintasa y otras enzimas, así que en un genoma sin *nodC* el mejor hit será otra proteína de esa familia, con un *score* mucho menor. Revisen la columna `score` de `resumen.txt`:
- ¿Hay genomas con un *score* mucho más bajo que los demás? ¿Cuáles?
- *Arminella tumorigenes* produce tumores en las plantas, como *Agrobacterium*, en lugar de nódulos. ¿Esperarían que tenga *nodC*?
- Si un genoma no tiene *nodC*, ¿debería estar en el árbol de *nodC*? Si deciden sacarlo, borren su archivo de `NODC/hits/` y vuelvan a correr solo el paso 5.

El árbol queda en `NODC/arbol_nodC.treefile`.

# 5. Árbol del genoma core
Ahora hacemos el árbol con los genes que están en todos los genomas. `anvi-get-sequences-for-gene-clusters` saca del pangenoma las secuencias de los grupos de genes que cumplen las condiciones que le pidamos:
- `--min-num-genomes-gene-cluster-occurs 10`: grupos que están en los 10 genomas.
- `--max-num-genes-from-each-genome 1`: grupos con una sola copia por genoma (genes de copia única).
- `--min-geometric-homogeneity-index 0.6` y `--min-functional-homogeneity-index 0.7`: descartan los grupos cuyas secuencias son muy distintas entre sí, ya sea en la posición de los huecos del alineamiento (geométrica) o en los aminoácidos (funcional). Así se evitan grupos mal formados.
- `--concatenate-gene-clusters`: alinea cada grupo y los pega en una sola secuencia por genoma.

Como la salida ya está alineada, no hace falta alinear otra vez con MAFFT. `anvi-gen-phylogenomic-tree` hace el árbol con FastTree.

```bash
nano 4_core.slurm
```

```bash
#!/bin/bash
#SBATCH --job-name=core
#SBATCH --output=4_core.log
#SBATCH --partition=dribe
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --time=72:00:00

module load miniconda/anvio-8.0
module load fasttree/2.1.10

mkdir -p CORE

anvi-get-sequences-for-gene-clusters -g RIZOBIOS-GENOMES.db \
                                     -p PAN/RIZOBIOS-PAN.db \
                                     --min-num-genomes-gene-cluster-occurs 10 \
                                     --max-num-genes-from-each-genome 1 \
                                     --min-geometric-homogeneity-index 0.6 \
                                     --min-functional-homogeneity-index 0.7 \
                                     --concatenate-gene-clusters \
                                     -o CORE/core.fa

anvi-gen-phylogenomic-tree -f CORE/core.fa -o CORE/arbol_core.nwk
```

```bash
sbatch 4_core.slurm
squeue -u $USER
```

Cuando termine:

```bash
tail 4_core.log
grep ">" CORE/core.fa
```

El log dice cuántos grupos de genes cumplieron las condiciones. Si `CORE/core.fa` sale vacío, ningún grupo cumplió todas las condiciones. En ese caso, cambien `10` por `9` en el script (grupos que están en al menos 9 de los 10 genomas) y vuelvan a enviarlo.

El árbol queda en `CORE/arbol_core.nwk`.

# 6. ANI entre los genomas
Para el ANI usamos pyANI directamente (`average_nucleotide_identity.py`), que además del cálculo hace las figuras de las matrices. Esto es útil en el HPC, porque ahí no podemos abrir la interfaz de anvi'o.
- `-m ANIm`: calcula el ANI alineando los genomas con MUMmer.
- `-g --gformat png,svg`: hace las figuras en PNG y SVG.

pyANI busca MUMmer en el `PATH`. En nuestro HPC, MUMmer está dentro del ambiente de dRep, así que agregamos esa carpeta al `PATH` con `export`. La carpeta `ANI` no debe existir antes de correr el script: si la tienen de un intento anterior, bórrenla con `rm -r ANI`.

```bash
nano 5_ani.slurm
```

```bash
#!/bin/bash
#SBATCH --job-name=ani
#SBATCH --output=5_ani.log
#SBATCH --partition=dribe
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --time=72:00:00

module load miniconda/anvio-8.0

# MUMmer
export PATH=/opt/python/miniconda3/envs/drep/bin:$PATH

average_nucleotide_identity.py -i GENOMAS -o ANI -m ANIm -g --gformat png,svg --workers 8
```

```bash
sbatch 5_ani.slurm
squeue -u $USER
```

Cuando termine:

```bash
ls ANI
cut -f 1-4 ANI/ANIm_percentage_identity.tab
```
La figura de ANI está en `ANI/ANIm_percentage_identity.png`.

# 7. Descargar los resultados y ver los árboles
Copien los resultados a su computadora con `scp`. Ejecuten esto en una terminal de **su computadora**, no en el HPC, y cambien `USUARIO` y `DIRECCION_DEL_HPC` por sus datos de acceso:

```bash
scp USUARIO@DIRECCION_DEL_HPC:~/Taller_GenBac/NODC/arbol_nodC.treefile .
scp USUARIO@DIRECCION_DEL_HPC:~/Taller_GenBac/CORE/arbol_core.nwk .
scp USUARIO@DIRECCION_DEL_HPC:~/Taller_GenBac/ANI/ANIm_percentage_identity.png .
```

Suban los dos árboles a [iTOL](https://itol.embl.de). En cada árbol, enraícen con *E. meliloti*: hagan clic en la rama de `E_meliloti_MABNR56` y elijan **Tree structure → Reroot the tree here**.

Para discutir:
- ¿Los géneros *Rhizobium*, *Arminella* y *Martinezella* forman grupos separados en el árbol del *core*?
- ¿El árbol de *nodC* tiene la misma forma que el árbol del *core*? Si hay genomas que cambian de lugar, ¿qué podría explicarlo? Piensen en dónde está *nodC* (el plásmido simbiótico) y en la transferencia horizontal de genes.
- En la figura de ANI, ¿qué pares de genomas tienen más de 95 % de identidad? ¿Son de la misma especie según sus nombres?

## ¡Hasta aquí la clase! Muchas gracias
