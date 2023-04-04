# Petunjuk Login ke Terminal
## 1. Login via username dan password :
```
ssh [username]@[ip_address]
```
```
ssh root@110.239.66.155
```

## 2. Login with keypair
```
ssh -i [key_file] [username]@[ip_address]
```

* same path
```bash
ssh -i training_bioinfo_peserta.pem root@110.239.69.17
```
* different path
```bash
ssh -i /opt/training_bioinfo_peserta.pem root@110.239.69.17
```


# Petunjuk Instalasi
## 1. Update and Upgrade Software
```sh
$ apt update -y && apt upgrade -y
```

## 2. Install Library
```bash
$ sudo apt install -y python3 python-is-python3 libbz2-dev liblzma-dev bzip2 gcc zlib1g-dev make openjdk-17-jre openjdk-17-jdk unzip
```

## 3. Install Software Pendukung
* SRAtoolkit
```bash
$ sudo apt -y install sra-toolkit
```

* BWA mem
```bash
$ sudo apt -y install bwa
```

* Samtools
```bash
$ sudo apt -y install samtools
```

* GATK
```bash
$ cd /opt
$ wget -o- https://github.com/broadinstitute/gatk/releases/download/4.3.0.0/gatk-4.3.0.0.zip
$ unzip gatk-4.3.0.0.zip
```

* BCFtools
```bash
$ cd /opt
$ wget -o- https://github.com/samtools/bcftools/releases/download/1.17/bcftools-1.17.tar.bz2
$ tar -xvf bcftools-1.17.tar.bz2
$ cd bcftools-1.17
$ ./configure
$ make
$ make install
```

* Picard
```bash
$ cd /opt
$ wget -o- https://github.com/broadinstitute/picard/releases/download/3.0.0/picard.jar
```

* Trimometric
```bash
$ cd /opt
$ wget -o- https://github.com/usadellab/Trimmomatic/files/5854859/Trimmomatic-0.39.zip
$ unzip Trimmomatic-0.39.zip
$ mv Trimmomatic-0.39 trimmomatic
$ cd trimmomatic
$ mv trimmomatic-0.39.jar trimmomatic.jar
```

Tambahkan PATH GATK, BCFtools, Picard dan Trimometric  kedalam .bashrc pada baris paling bawah
```bash
nano ~/.bashrc
export PATH=$PATH:/opt/
export PATH=$PATH:/opt/trimmomatic/
export PATH=$PATH:/opt/gatk-4.3.0.0/
export PATH=$PATH:/opt/bcftools-1.17/
```

Tekan CTRL+X untuk keluar dari editor

Reload PATH
```bash
source ~/.bashrc
```

# Petunjuk Instalasi Parabricks
## Install Docker
``` apt install docker.io ```

## Check Nvidia Driver
``` nvidia-smi ```
> versi driver nvdia harus lebih besar dari 465.32

## Install Clara parabricks
```docker pull nvcr.io/nvidia/clara/clara-parabricks:<TAG>```

```docker pull nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1```
>TAG : version clara parabricks
