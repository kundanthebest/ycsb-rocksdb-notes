# YCSB + Custom RocksDB 7.2.2 — Setup Cheat Sheet

## JAVA

```bash
sudo apt-get install -y openjdk-8-jdk
echo 'export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
javac -version    # must print 1.8.x
```

## REMOVE TCMALLOC (do this BEFORE building RocksDB)

If tcmalloc is on the system, RocksDB's Makefile auto-links it and the JNI lib will SIGSEGV inside the JVM. Purge it before building:

```bash
# Check if it's installed
dpkg -l | grep -E "tcmalloc|gperftools"
ldconfig -p | grep tcmalloc

# Remove
sudo apt-get remove --purge -y libgoogle-perftools-dev libtcmalloc-minimal4 google-perftools
sudo apt-get autoremove -y

# Confirm it's gone
ldconfig -p | grep tcmalloc   # must print nothing
```

## ROCKSDB

```bash
# 1. Install build deps
sudo apt-get install -y build-essential libgflags-dev libsnappy-dev \
    zlib1g-dev libbz2-dev liblz4-dev libzstd-dev maven cmake

# 2. Clone + checkout 7.2.2
git clone https://github.com/facebook/rocksdb.git
cd rocksdb
git checkout v7.2.2

# 3. Build (DISABLE_WARNING_AS_ERROR fixes newer-GCC compile errors)
make clean
DEBUG_LEVEL=0 DISABLE_WARNING_AS_ERROR=1 make -j$(nproc) rocksdbjava

# 4. Verify tcmalloc NOT linked into the JNI lib
ldd java/target/librocksdbjni-linux64.so | grep -i tcmalloc   # must be empty

# 5. Install JAR into local Maven repo
mvn org.apache.maven.plugins:maven-install-plugin:3.1.1:install-file \
  -Dfile=java/target/rocksdbjni-7.2.2-linux64.jar \
  -DgroupId=org.rocksdb -DartifactId=rocksdbjni \
  -Dversion=7.2.2 -Dpackaging=jar
```

## YCSB

```bash
# 1. Clone + branch
git clone https://github.com/brianfrankcooper/YCSB.git
cd YCSB
git checkout -b rocksdb-7.2.2

# 2. Edit rocksdb/pom.xml: set rocksdbjni version to 7.2.2
#    (change <rocksdb.version> property or the rocksdbjni <dependency> block)

# 3. Build the binding
mvn -pl site.ycsb:rocksdb-binding -am clean package -DskipTests

# 4. Untar the built binding (tarball lands in rocksdb/target/)
cd rocksdb/target
tar xzf ycsb-rocksdb-binding-0.18.0-SNAPSHOT.tar.gz
cd ../..

# 5. Verify custom jar got picked up
ls rocksdb/target/ycsb-rocksdb-binding-0.18.0-SNAPSHOT/lib/ | grep rocksdb
# must show: rocksdbjni-7.2.2.jar
```

## FILESYSTEM (NVMe)

```bash
sudo mkfs.ext4 -F /dev/nvme0n1
sudo mkdir -p /mnt/test
sudo mount /dev/nvme0n1 /mnt/test
sudo chown -R $USER:$USER /mnt/test
df -h /mnt/test
```

## RUN

```bash
export YCSB_BIN=$PWD/rocksdb/target/ycsb-rocksdb-binding-0.18.0-SNAPSHOT/bin/ycsb.sh

# LOAD (no optionsfile — RocksDB generates OPTIONS-* during load)
$YCSB_BIN load rocksdb -s -P load.conf -p rocksdb.dir=/mnt/test/ | tee load.log

# Find generated options file
ls /mnt/test/OPTIONS-*

# RUN (use the OPTIONS-XXXXXX that just got created)
$YCSB_BIN run rocksdb -s -P update.conf \
  -p rocksdb.dir=/mnt/test/ \
  -p rocksdb.optionsfile=/mnt/test/OPTIONS-000009 | tee run.log
```

## CONFIG FILES

**load.conf**
```properties
recordcount=200000000
operationcount=200000000
workload=site.ycsb.workloads.CoreWorkload
readallfields=true
readproportion=0.5
updateproportion=0.5
scanproportion=0
insertproportion=0
requestdistribution=zipfian
fieldlength=4096
fieldcount=6
hdrhistogram.percentiles=95,99,99.9,99.99
threadcount=32
```

**update.conf**
```properties
recordcount=200000000
operationcount=200000000
workload=site.ycsb.workloads.CoreWorkload
readallfields=true
readproportion=0
updateproportion=1
scanproportion=0
insertproportion=0
requestdistribution=zipfian
fieldlength=4096
fieldcount=6
hdrhistogram.percentiles=95,99,99.9,99.99
threadcount=32
```
