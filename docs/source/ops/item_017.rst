=========
Computing
=========

The following computers are in use in the Imaging Group.

IT standard IOC platforms
=========================

Recommended rack-mount IOC, SSF/Mini/IOC, and workstation/NX platforms can
be ordered following the instructions provided `here
<https://anl.box.com/s/iw6hpbnl09htihvp25eiek2kxs54iwsd>`_.

Data analysis
=============

.. _cluster_folder: https://anl.box.com/s/cwqbvet2qv8239nhrof0qemyohd0jho3
.. _cluster: https://anl.box.com/s/uysvb5ujnlugmd16r2f6o10fem9rjgvr
.. _cluster_ram: https://anl.box.com/s/0iueo9mnndywf85ajyagtr7kfu6r1zrh
.. _cluster_01: https://anl.box.com/s/oc9g49r6an1lcwh0d5gzisno6ef5yni1
.. _cluster_02: https://anl.box.com/s/7onv5ju2rt42w15uz689pbuslfelpvz9
.. _cluster_quote: https://anl.box.com/s/j7wz6li4afoq2gs5g8feehmmz8q7whuy
.. _cluster_quote_01: https://anl.box.com/s/06nkozbmkhu5qsi61njcgm1qs3ug8pcg
.. _cluster_quote_02: https://anl.box.com/s/hz9l2whlju2a81tyr4k9e07ukc8m4zkn
.. _eberlight_01: https://anl.box.com/s/njzf1ya4vlryd6bc3a61fn54g4nkol7o
.. _eberlight_02: https://anl.box.com/s/cd77y9uwtesx2cfo60q69ekt1ua9wrc4
.. _tomo6_parts: https://anl.box.com/s/qr2zcqzvwfveyp2k5wcy6d17epqbo1nk
.. _tomo6_quote: https://anl.box.com/s/9l8cafjr6k1252oln7ksmvj0le80vwee

+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+
| Station   | Name               | Product          | Part list         | Model                                     | Quote                  |
+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomo 1-2           | MNJ15421064      | `cluster`_        | Supermicro 740GP-TNRT node                | `cluster_quote`_       |
+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomo 1-2 (RAM)     | MNJ15590206      | `cluster_ram`_    | 16× 128GB MEM-DR412L-SL01-ER32            | `cluster_ram`_         |
+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomo 3             | MNJ15421064      | `cluster_01`_     | Supermicro 740GP-TNRT node                | `cluster_quote_01`_    |
+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomo 4-5 (SXM-4)   | MNJ16235754      | `cluster_02`_     | Supermicro 220GQ-TNAR+ node               | `cluster_quote_02`_    |
+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomo6              | 220U-MTNR-OTO-17 | `tomo6_parts`_    | Supermicro SYS-220U-MTNR Ultra 2U         | `tomo6_quote`_         |
+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+
| eBERlight | eberproc1-2        | MNJ16187026      | `eberlight_01`_   | Supermicro 740GP-TNRT node                | `eberlight_02`_        |
+-----------+--------------------+------------------+-------------------+-------------------------------------------+------------------------+

Current memory configuration for tomo1–5 is documented in `this spreadsheet
<https://anl.box.com/s/ywjtwzk6q9su93pizzbdk90q77g0doo7>`_.

GPU configuration for tomo1–5 (driver version 590.48.01 on all nodes):

+-------+--------+------------------+------------------+
| Name  | # GPUs | Model            | Memory (per GPU) |
+-------+--------+------------------+------------------+
| tomo1 | 2      | NVIDIA A100 PCIe | 40 GB            |
+-------+--------+------------------+------------------+
| tomo2 | 2      | NVIDIA A100 PCIe | 40 GB            |
+       +--------+------------------+------------------+
|       | 1      | NVIDIA A100 SXM4 | 40 GB            |
+-------+--------+------------------+------------------+
| tomo3 | 1      | NVIDIA A100 PCIe | 80 GB            |
+       +--------+------------------+------------------+
|       | 1      | NVIDIA A100 SXM4 | 40 GB            |
+-------+--------+------------------+------------------+
| tomo4 | 4      | NVIDIA A100 SXM4 | 40 GB            |
+-------+--------+------------------+------------------+
| tomo5 | 4      | NVIDIA A100 SXM4 | 40 GB            |
+-------+--------+------------------+------------------+

RAM configuration for tomo1–5:

+-------+-----------+-----------+-------------+---------------------+
| Name  | Total RAM | # Modules | Module size | Part Number         |
+-------+-----------+-----------+-------------+---------------------+
| tomo1 | 2 TB      | 16        | 128 GB      | M393AAG40M32-CAE    |
+-------+-----------+-----------+-------------+---------------------+
| tomo2 | 2 TB      | 16        | 128 GB      | M393AAG40M32-CAE    |
+-------+-----------+-----------+-------------+---------------------+
| tomo3 | 1 TB      | 8         | 128 GB      | M393AAG40M32-CAE    |
+-------+-----------+-----------+-------------+---------------------+
| tomo4 | 2 TB      | 16        | 128 GB      | 72ASQ16G72PSZ-3S2B1 |
+-------+-----------+-----------+-------------+---------------------+
| tomo5 | 4 TB      | 16        | 128 GB      | M393AAG40M32-CAE    |
+       +           +-----------+-------------+---------------------+
|       |           | 16        | 128 GB      | 72ASQ16G72PSZ-3S2B1 |
+-------+-----------+-----------+-------------+---------------------+

Spare RAM modules on hand — **32 × Samsung 64 GB DDR4-3200 ECC RDIMMs**
(``M393A8G40AB2-CWEBY``):

+--------------+-----------+----------+--------------------+----------------------------+
| Manufacturer | # on hand | Capacity | Part Number        | Type / Speed               |
+==============+===========+==========+====================+============================+
| Samsung      | 32        | 64 GB    | M393A8G40AB2-CWEBY | DDR4-3200 ECC RDIMM, 2Rx4  |
|              |           |          |                    | (PC4-3200AA)               |
+--------------+-----------+----------+--------------------+----------------------------+

Date code ``2303`` (week 03 of 2023), made in Korea; example serial
``Y0414C030324A61EF9``. Registered ECC RDIMM — for Supermicro / other
server boards whose QVL supports ``RDIMM 2Rx4 @ 3200 MT/s``; not
compatible with boards that require unbuffered DIMMs (UDIMM).

Storage
=======

.. _disk_array_01: https://anl.box.com/s/zzyvv7w80ltwbtf09zrjiqiw7ak6i7ge
.. _disk_array_quote_01: https://anl.box.com/s/sbft8cbt2xcpzuuvikixr82dn9jf6zog
.. _disk_array_02: https://anl.box.com/s/d8b1xb6e99e6vggqv5dd9z02luefo7hw
.. _disk_array_quote_02: https://anl.box.com/s/o1sh7nfxzqhcb6qef19f9s7ogavobv0g
.. _disk_array_03: https://anl.box.com/s/2qssygdx83qkwo8up448khrzd26fm08p
.. _disk_array_quote_03: https://anl.box.com/s/bd2i81zg4kcgecp4kd8740udf2fqwii7
.. _ssd_array_quote_03: https://anl.box.com/s/tmwq8cpiicl378c62yxbu6r3gnlek7lu

+-----------+--------------------+---------------+-------------------+-------------------------------------------+------------------------+
| Station   | Name               | Product       | Part list         | Model                                     | Quote                  |
+-----------+--------------------+---------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomodata1          | MNJ15508749   | `disk_array_01`_  | SYS-220U-TNR storage                      | `disk_array_quote_01`_ |
+-----------+--------------------+---------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomodata2          | MNJ18897861   | `disk_array_02`_  | SYS-220U-TNR storage                      | `disk_array_quote_02`_ |
+-----------+--------------------+---------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomodata3          | MNJ18897861   | `disk_array_03`_  | SYS-220U-TNR storage                      | `disk_array_quote_03`_ |
+-----------+--------------------+---------------+-------------------+-------------------------------------------+------------------------+
| 2-BM      | tomodata3 SSD      | MNJ21584605   | 12× SSD 15 TB     | Solidigm P5316 15.36T NVMe PCIe4x4 QLC    | `ssd_array_quote_03`_  |
+-----------+--------------------+---------------+-------------------+-------------------------------------------+------------------------+

The disk-array configuration for tomodata1–3 is documented in `this spreadsheet
<https://anl.box.com/s/ywjtwzk6q9su93pizzbdk90q77g0doo7>`_.

Current NVMe SSD array status for tomodata2 and tomodata3:

+-----------+-----------+--------+-------+---------------------------------------------+----------------+-----------+
| Station   | Name      | RAID   | # SSD | Drive model                                 | Usable         | Redundancy|
+-----------+-----------+--------+-------+---------------------------------------------+----------------+-----------+
| 2-BM      | tomodata2 | 0      | 20    | Intel SSDPF2KX153T1 14 TB NVMe              | ~266 TB        | None      |
+-----------+-----------+--------+-------+---------------------------------------------+----------------+-----------+
| 2-BM      | tomodata3 | 5      | 21    | Intel SSDPF2KX153T1 +                       | ~266 TB        | 1 drive   |
|           |           |        |       | Solidigm SSDPF2NV153TZ 14 TB NVMe (mixed)   |                |           |
+-----------+-----------+--------+-------+---------------------------------------------+----------------+-----------+

Sequential I/O throughput measured with ``fio`` (native on the storage
host, 1 MiB block, ``--direct=1``, ``libaio``, single job) on 2026-08-06:

+-----------+-----------+--------+-----------+---------------+---------------+
| Station   | Name      | RAID   | Test file | Sequential    | Sequential    |
|           |           |        |           | write         | read          |
+-----------+-----------+--------+-----------+---------------+---------------+
| 2-BM      | tomodata2 | 0      | 100 GiB   | 25.8 GB/s     | 36.4 GB/s     |
+-----------+-----------+--------+-----------+---------------+---------------+
| 2-BM      | tomodata3 | 5      | 20 GiB    | 2.33 GB/s     | 13.1 GB/s     |
+-----------+-----------+--------+-----------+---------------+---------------+

tomodata1 was offline at the time of measurement and is not reported.
The tomodata3 write rate reflects the RAID-5 parity cost for a
single-stream writer; multi-stream writes are expected to be higher.

Reproduce with::

    fio --name=seq_write --directory=<mount> --rw=write --bs=1M \
        --size=100G --numjobs=1 --iodepth=8 --direct=1 \
        --ioengine=libaio --end_fsync=1 --group_reporting
    fio --name=seq_read  --directory=<mount> --rw=read  --bs=1M \
        --size=100G --numjobs=1 --iodepth=8 --direct=1 \
        --ioengine=libaio --group_reporting

Data collection
===============

.. _pg10ge label: https://anl.box.com/s/oslaky958be3vyifda2xyq4tv0v9v7pz
.. _pg10ge SM: https://anl.box.com/s/m1u8o62wbr27n26iotfnbhgpncwsapcq
.. _lyra label: https://anl.box.com/s/lrjiwsfzwbe51gueb6vpyinqav86qx6o
.. _lyra SM: https://anl.box.com/s/dv0ub0gdjhs7q3h50ehgro6gaesbxcjf
.. _tomdet label: https://anl.box.com/s/b6qqmbplxsbxjbpmfkdb8ayrzabo9w4x
.. _tomdet SM: https://anl.box.com/s/67l25mjm9vkoxnbkydjubfl3ge9wmvs2
.. _SYS 521E WR: https://www.supermicro.com/en/products/system/up/2u/sys-521e-wr
.. _tomdet part list: https://anl.box.com/s/ypx1kn3ejyqpl934otd9kxug8gdjapxn

Detector-control computers at 2-BM:

+-----------+--------------+-------------------+-----------------+--------------------------+----------------------------------------+
| Station   | Name         | Model             | Product No.     | Serial No.               | Manual                                 |
+-----------+--------------+-------------------+-----------------+--------------------------+----------------------------------------+
| 2-BM-A    | pg10ge       | HP Z8 G4          | 3GF37UT#ABA     | `pg10ge label`_          | `pg10ge SM`_                           |
+-----------+--------------+-------------------+-----------------+--------------------------+----------------------------------------+
| 2-BM-B    | lyra         | HP EliteDesk 800  | P4K18UT#ABA     | `lyra label`_            | `lyra SM`_                             |
+-----------+--------------+-------------------+-----------------+--------------------------+----------------------------------------+
| 2-BM-B    | tomdet (*)   | Supermicro        | `SYS 521E WR`_  | `tomdet label`_          | `tomdet part list`_ `tomdet SM`_       |
+-----------+--------------+-------------------+-----------------+--------------------------+----------------------------------------+

Compatible memory modules for Supermicro SYS-521E-WR (*):

+-------------+------------+-----------------------+------------------------------------------------------+
| Type        | Capacity   | Part Number           | Description                                          |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-4800   | 16 GB      | MEM-DR516MB-ER48      | 16GB DDR5-4800 1RX8 (16Gb) RDIMM                     |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-4800   | 32 GB      | MEM-DR532MD-ER48      | 32GB DDR5-4800 2RX8 (16Gb) RDIMM                     |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-4800   | 64 GB      | MEM-DR564MC-ER48      | 64GB DDR5-4800 2RX4 (16Gb) RDIMM                     |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-4800   | 96 GB      | MEM-DR596NC-ER48      | 96GB DDR5-4800 2Rx4 LP (24Gb) ECC RDIMM              |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-5600   | 16 GB      | MEM-DR516MB-ER56      | 16GB DDR5-5600 1RX8 ECC RDIMM                        |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-5600   | 32 GB      | MEM-DR532MD-ER56      | 32GB DDR5-5600 2Rx8 ECC RDIMM                        |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-5600   | 64 GB      | MEM-DR564MC-ER56      | 64GB DDR5-5600 2Rx4 ECC RDIMM                        |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-5600   | 96 GB      | MEM-DR596NC-ER56      | 96GB DDR5-5600 2RX4 RDIMM                            |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-5600   | 128 GB     | MEM-DR512PC-ER56      | 128GB DDR5-5600 2Rx4 LP (32Gb) ECC RDIMM, HF, RoHS   |
+-------------+------------+-----------------------+------------------------------------------------------+
| DDR5-5600   | 128 GB     | MEM-DR512L-CL02-ER56  | 128GB DDR5-5600 2Rx4 (32Gb) ECC RDIMM, HF, RoHS      |
+-------------+------------+-----------------------+------------------------------------------------------+

Visualization and reconstruction
================================

.. _tomvis label: https://anl.box.com/s/y6z6rlvh464xyzfi8dqkhnt1zns83k05
.. _tomrec label: https://anl.box.com/s/kpbuvmqr4y0a3lkw2dc29k8elblni9zr
.. _z8g5 parts: https://anl.box.com/s/kjwvu33quk5hxmd1ao11guewtihs7nv0
.. _z8g5 quote: https://anl.box.com/s/oryyp9y40vs82vv10tqm1qyvppmdboo7
.. _z8g5 po: https://anl.box.com/s/alttbczz2crduq7np7k8uwd4wj0wjh87

Two HP Z8 G5 tower workstations installed at 2-BM-B, one dedicated to
data visualization (``tomvis``) and one to tomographic reconstruction
(``tomrec``):

+-----------+------------+------------------+---------------+------------------+------------------+------------------+------------------+
| Station   | Name       | Model            | Product No.   | Serial No.       | Part list        | Quote            | PO               |
+-----------+------------+------------------+---------------+------------------+------------------+------------------+------------------+
| 2-BM-B    | tomvis     | HP Z8 G5 Tower   | E4LP0UC#ABA   | `tomvis label`_  | `z8g5 parts`_    | `z8g5 quote`_    | `z8g5 po`_       |
+-----------+------------+------------------+---------------+------------------+------------------+------------------+------------------+
| 2-BM-B    | tomrec     | HP Z8 G5 Tower   | E4LP0UC#ABA   | `tomrec label`_  | `z8g5 parts`_    | `z8g5 quote`_    | `z8g5 po`_       |
+-----------+------------+------------------+---------------+------------------+------------------+------------------+------------------+

Both machines were quoted by MNJ Technologies as product ``MNJ21734957``
on quote ``S001820934`` (2026-07-24) and purchased as two units on
Argonne purchase order ``C1057538`` (2026-09-11, contract ``0I-60068``).
They are built to the same HP configuration ID ``55930817``, so the
visualization and reconstruction split is a matter of role, not of
hardware.

+-------------------------+---------------------------------------------------------------+
| Component               | Description                                                   |
+=========================+===============================================================+
| Base unit               | HP Z8 TWR Base Unit G5, 1450 W 100 V/20 A (``4Y2D1AV``)       |
+-------------------------+---------------------------------------------------------------+
| Processor               | Intel Xeon 6548Y+ vPro Enterprise, 4.10 GHz, 60 MB,           |
|                         | 32 cores, 250 W (``9Z6X3AV``)                                 |
+-------------------------+---------------------------------------------------------------+
| Memory                  | 64 GB (2 × 32 GB) DDR5-5600 ECC registered DIMM               |
|                         | (``A02V0AV``)                                                 |
+-------------------------+---------------------------------------------------------------+
| Graphics                | NVIDIA T400E 4 GB, 4 × mDP (``A4KM0AV``)                      |
+-------------------------+---------------------------------------------------------------+
| M.2 storage             | 2 × HP Z Turbo 2 TB PCIe-4x4 2280 TLC M.2 SSD                 |
|                         | (``3F2Z8AV``, ``3F2Z4AV``); OS loaded to M.2 (``3F4K4AV``)    |
+-------------------------+---------------------------------------------------------------+
| Disk storage            | 2 × 12 TB 7200 RPM SATA-6G 3.5 in enterprise HDD              |
|                         | (``5B0S0AV``, ``5B0S1AV``)                                    |
+-------------------------+---------------------------------------------------------------+
| Operating system        | Windows 11 Pro 64 for Workstations (``4X3S8AV``)              |
+-------------------------+---------------------------------------------------------------+
| Warranty                | 1/1/1 material/labor/onsite (``6Z327AV``) plus HP 3-year      |
|                         | onsite with DMR HE workstation support (``U61CFE``)           |
+-------------------------+---------------------------------------------------------------+

The stock NVIDIA T400E is a 4 GB display adapter, not a compute card:
``tomrec`` relies on its 32 Xeon cores for CPU-based reconstruction, and
GPU-accelerated reconstruction should be run on the tomo1–6 cluster
nodes described under `Data analysis`_ above.
