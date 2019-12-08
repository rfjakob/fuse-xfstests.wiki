Versions
--------
* https://github.com/rfjakob/fuse-xfstests/commit/ab1d77ccdb8cf16f79cb312bcb3aaadb23660807
* https://github.com/hanwen/go-fuse/commit/da5ff9a7704625524f7ce11954d20c0c1a20e002

Results Package
---------------
[results.loopback.2019-12-08.tar.xz](results.loopback.2019-12-08.tar.xz)

Output
------

```
fuse-xfstests$ sudo ./check-loopback
fuse-xfstests gocryptfs-2018-08-18/aacd9c46
Sun 08 Dec 2019 01:38:34 PM UTC

loopback is /usr/local/bin/loopback
FSTYP         -- fuse.loopback
PLATFORM      -- Linux/x86_64 brikett 5.3.12-300.fc31.x86_64
MKFS_OPTIONS  -- /var/tmp/fuse-xfstests/check-loopback/scratchdev
MOUNT_OPTIONS -- -o context=system_u:object_r:root_t:s0 /var/tmp/fuse-xfstests/check-loopback/scratchdev /var/tmp/fuse-xfstests/check-loopback/scratchdir

generic/001 5s ... - output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/001.out.bad)
    --- tests/generic/001.out	2018-01-20 14:29:39.057451924 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/001.out.bad	2019-12-08 14:38:39.610540986 +0100
    @@ -1,9 +1,14 @@
     QA output created by 001
     cleanup
     setup ....................................
    -iter 1 chain ... check ....................................
    -iter 2 chain ... check ....................................
    -iter 3 chain ... check ....................................
    -iter 4 chain ... check ....................................
    ...
    (Run 'diff -u tests/generic/001.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/001.out.bad'  to see the entire diff)
generic/002 1s ...  0s
generic/003	[not run] atime related mount options have no effect on fuse.loopback
generic/004	[not run] O_TMPFILE is not supported
generic/005 0s ...  0s
generic/006 2s ...  1s
generic/007 4s ...  5s
generic/008	[not run] xfs_io fzero failed (old kernel/wrong fs?)
generic/009	[not run] xfs_io fzero failed (old kernel/wrong fs?)
generic/010 0s ...  0s
generic/011 2s ...  1s
generic/012	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/013 7s ...  7s
generic/014 1s ...  1s
generic/015	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/016	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/017	[not run] xfs_io fiemap failed (old kernel/wrong fs?)
generic/018	[not run] defragmentation not supported for fstype "fuse.loopback"
generic/020 0s ...  0s
generic/021	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/022	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/023 1s ...  1s
generic/024 1s ...  0s
generic/025 0s ...  1s
generic/026	[not run] fuse.loopback does not define maximum ACL count
generic/027	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/028 5s ...  5s
generic/029 1s ...  1s
generic/030 1s ...  2s
generic/031	[not run] xfs_io fcollapse failed (old kernel/wrong fs?)
generic/032	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/033	[not run] xfs_io fzero failed (old kernel/wrong fs?)
generic/034	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/035	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/035.out.bad)
    --- tests/generic/035.out	2018-01-20 14:29:39.062451937 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/035.out.bad	2019-12-08 14:39:08.103664782 +0100
    @@ -1,3 +1,4 @@
     QA output created by 035
     overwriting regular file:
     overwriting directory:
    +nlink is 68, should be 0
    ...
    (Run 'diff -u tests/generic/035.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/035.out.bad'  to see the entire diff)
generic/036 11s ...  10s
generic/037 3s ...  3s
generic/038	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/039	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/040	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/041	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/043	[not run] fuse.loopback does not support shutdown
generic/044	[not run] fuse.loopback does not support shutdown
generic/045	[not run] fuse.loopback does not support shutdown
generic/046	[not run] fuse.loopback does not support shutdown
generic/047	[not run] fuse.loopback does not support shutdown
generic/048	[not run] fuse.loopback does not support shutdown
generic/049	[not run] fuse.loopback does not support shutdown
generic/050	[not run] fuse.loopback does not support shutdown
generic/051	[not run] fuse.loopback does not support shutdown
generic/052	[not run] fuse.loopback does not support shutdown
generic/053 0s ...  0s
generic/054	[not run] fuse.loopback does not support shutdown
generic/055	[not run] fuse.loopback does not support shutdown
generic/056	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/057	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/058	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/059	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/060	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/061	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/062	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/062.out.bad)
    --- tests/generic/062.out	2018-01-20 14:29:39.067451950 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/062.out.bad	2019-12-08 14:39:29.710758665 +0100
    @@ -13,7 +13,7 @@
     
     *** set/get one initially empty attribute
     # file: SCRATCH_MNT/reg
    -user.name
    +user.name=""
     
     *** overwrite empty, set several new attributes
    ...
    (Run 'diff -u tests/generic/062.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/062.out.bad'  to see the entire diff)
generic/063	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/064	[not run] xfs_io fiemap failed (old kernel/wrong fs?)
generic/065	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/066	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/067	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/068	[not run] fuse.loopback does not support freezing
generic/069	 116s
generic/070	 4s
generic/071	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/072	[not run] xfs_io fcollapse failed (old kernel/wrong fs?)
generic/073	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/074	 557s
generic/075	 19s
generic/076	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be local device
generic/077	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/078	[not run] fs doesn't support RENAME_WHITEOUT
generic/079	[not run] file system doesn't support chattr +ia
generic/080	 2s
generic/081	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/082	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/083	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/084	 6s
generic/085	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/086	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/087	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/087.out.bad)
    --- tests/generic/087.out	2018-01-20 14:29:39.069451955 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/087.out.bad	2019-12-08 14:51:18.085809017 +0100
    @@ -1,7 +1,7 @@
     QA output created by 087
     t a 600 file owned by (99/99) as user/group(99/99)  PASS
     T a 600 file owned by (99/99) as user/group(99/99)  PASS
    -t a 600 file owned by (99/99) as user/group(100/99)  PASS
    -T a 600 file owned by (99/99) as user/group(100/99)  PASS
    +t a 600 file owned by (99/99) as user/group(100/99)  FAIL
    +T a 600 file owned by (99/99) as user/group(100/99)  FAIL
    ...
    (Run 'diff -u tests/generic/087.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/087.out.bad'  to see the entire diff)
generic/088	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/088.out.bad)
    --- tests/generic/088.out	2018-06-27 21:12:13.629235005 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/088.out.bad	2019-12-08 14:51:18.299809946 +0100
    @@ -1,9 +1,10 @@
     QA output created by 088
    +-rw-r--r--. 1 500 users 0 Dec  8 14:51 TEST_DIR/t_access
     access(TEST_DIR/t_access, 0) returns 0
     access(TEST_DIR/t_access, R_OK) returns 0
     access(TEST_DIR/t_access, W_OK) returns 0
    -access(TEST_DIR/t_access, X_OK) returns -1
    +access(TEST_DIR/t_access, X_OK) returns 0
    ...
    (Run 'diff -u tests/generic/088.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/088.out.bad'  to see the entire diff)
generic/089	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/089.out.bad)
    --- tests/generic/089.out	2018-01-20 14:29:39.070451958 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/089.out.bad	2019-12-08 14:51:49.350944701 +0100
    @@ -5,7 +5,7 @@
     completed 10000 iterations
     directory entries:
     t_mtab
    -completed 50 iterations
    +can't open lock file t_mtab~: Is a directory
     completed 50 iterations
     completed 50 iterations
    ...
    (Run 'diff -u tests/generic/089.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/089.out.bad'  to see the entire diff)
generic/090	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/091	 7s
generic/092	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/093	 0s
generic/094	[not run] xfs_io fiemap failed (old kernel/wrong fs?)
generic/095	[not run] fio utility required, skipped this test
generic/096	[not run] xfs_io fzero failed (old kernel/wrong fs?)
generic/097	 0s
generic/098	 1s
generic/099	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/099.out.bad)
    --- tests/generic/099.out	2018-06-27 21:12:13.630235009 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/099.out.bad	2019-12-08 14:51:59.230987578 +0100
    @@ -22,27 +22,27 @@
     Expect to PASS
     Test was executed
     Expect to FAIL
    -./file1: Permission denied
    +Test was executed
     
     --- Test group permissions ---
    ...
    (Run 'diff -u tests/generic/099.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/099.out.bad'  to see the entire diff)
generic/100	 12s
generic/101	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/102	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/103	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/104	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/105	 0s
generic/106	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/107	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/108	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/109	 2s
generic/110	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/111	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/112	 11s
generic/113	 58s
generic/114	[not run] device block size: 4096 greater than 512
generic/115	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/116	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/117	 13s
generic/118	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/119	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/120	[not run] atime related mount options have no effect on fuse.loopback
generic/121	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/122	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/123	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/123.out.bad)
    --- tests/generic/123.out	2018-01-20 14:29:39.074451968 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/123.out.bad	2019-12-08 14:53:39.218421517 +0100
    @@ -1,7 +1,3 @@
     QA output created by 123
    -Permission denied
    -Permission denied
    -Permission denied
    -Permission denied
    -foo
    -bar
    ...
    (Run 'diff -u tests/generic/123.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/123.out.bad'  to see the entire diff)
generic/124	 2s
generic/126	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/126.out.bad)
    --- tests/generic/126.out	2018-01-20 14:29:39.074451968 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/126.out.bad	2019-12-08 14:53:41.854432957 +0100
    @@ -8,12 +8,12 @@
     r a 004 file owned by (99/99) as user/group(12/100)  PASS
     r a 040 file owned by (99/99) as user/group(200/99)  PASS
     r a 400 file owned by (99/99) as user/group(99/500)  PASS
    -r a 000 file owned by (99/99) as user/group(99/99)  FAIL
    -w a 000 file owned by (99/99) as user/group(99/99)  FAIL
    +r a 000 file owned by (99/99) as user/group(99/99)  PASS
    +w a 000 file owned by (99/99) as user/group(99/99)  PASS
    ...
    (Run 'diff -u tests/generic/126.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/126.out.bad'  to see the entire diff)
generic/127	 474s
generic/128	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/128.out.bad)
    --- tests/generic/128.out	2018-01-20 14:29:39.074451968 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/128.out.bad	2019-12-08 15:01:36.076504739 +0100
    @@ -1 +1,2 @@
     QA output created by 128
    +Error: we shouldn't be able to ls the directory
    ...
    (Run 'diff -u tests/generic/128.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/128.out.bad'  to see the entire diff)
generic/129	 16s
generic/130	 7s
generic/131	 1s
generic/132	 16s
generic/133	 140s
generic/134	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/135	 1s
generic/136	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/137	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/138	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/139	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/140	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/141	 0s
generic/142	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/143	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/144	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/145	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/146	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/147	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/148	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/149	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/150	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/151	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/152	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/153	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/154	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/155	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/156	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/157	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/158	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/159	[not run] file system doesn't support chattr +i
generic/160	[not run] file system doesn't support chattr +i
generic/161	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/162	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/163	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/164	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/165	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/166	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/167	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/168	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/169	 1s
generic/170	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/171	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/172	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/173	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/174	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/175	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/176	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/177	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/178	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/179	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/180	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/181	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/182	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/183	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/184	[failed, exit status 1]- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/184.out.bad)
    --- tests/generic/184.out	2018-01-20 14:29:39.081451987 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/184.out.bad	2019-12-08 15:04:53.360372861 +0100
    @@ -1 +1,2 @@
     QA output created by 184 - silence is golden
    +./tests/generic/184: line 36: /var/tmp/fuse-xfstests/check-loopback/testdir/null: Permission denied
    ...
    (Run 'diff -u tests/generic/184.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/184.out.bad'  to see the entire diff)
generic/185	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/186	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/187	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/188	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/189	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/190	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/191	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/192	[not run] atime related mount options have no effect on fuse.loopback
generic/193	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/193.out.bad)
    --- tests/generic/193.out	2018-01-20 14:29:39.083451992 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/193.out.bad	2019-12-08 15:04:57.355390441 +0100
    @@ -3,32 +3,25 @@
     testing ATTR_UID
     
     user: chown root owned file to qa_user (should fail)
    -chown: changing ownership of 'test.root': Operation not permitted
     user: chown root owned file to root (should fail)
    -chown: changing ownership of 'test.root': Operation not permitted
     user: chown qa_user owned file to qa_user (should succeed)
    ...
    (Run 'diff -u tests/generic/193.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/193.out.bad'  to see the entire diff)
generic/194	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/195	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/196	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/197	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/198	 1s
generic/199	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/200	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/201	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/202	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/203	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/204	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/205	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/206	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/207	 1s
generic/208	 200s
generic/209	 31s
generic/210	 0s
generic/211	 0s
generic/212	 1s
generic/213	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/214	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/215	 2s
generic/216	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/217	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/218	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/219	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/220	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/221	 1s
generic/222	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/223	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/224	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/225	[not run] xfs_io fiemap failed (old kernel/wrong fs?)
generic/226	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/227	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/228	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/229	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/230	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/231	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/232	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/233	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/234	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/235	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/236	 2s
generic/237	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/237.out.bad)
    --- tests/generic/237.out	2018-01-20 14:29:39.088452005 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/237.out.bad	2019-12-08 15:09:06.196485429 +0100
    @@ -1,4 +1,3 @@
     QA output created by 237
     Expect to FAIL
    -setfacl: file1: Operation not permitted
     Test over.
    ...
    (Run 'diff -u tests/generic/237.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/237.out.bad'  to see the entire diff)
generic/238	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/239	 8s
generic/240	[not run] fs block size must be larger than the device block size.  fs block size: 4096, device block size: 4096
generic/241	 72s
generic/242	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/243	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/244	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/245	 0s
generic/246	 0s
generic/247	 36s
generic/248	 0s
generic/249	 3s
generic/250	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/252	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/253	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/254	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/255	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/256	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/257	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/257.out.bad)
    --- tests/generic/257.out	2018-01-20 14:29:39.090452011 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/257.out.bad	2019-12-08 15:11:09.274027016 +0100
    @@ -1,2 +1,339 @@
     QA output created by 257
    +getdents returned 0 on entry 169
    +entry 169 has inode 5912663, expected 5912714
    +getdents returned 0 on entry 168
    +entry 168 has inode 5912663, expected 5912804
    +getdents returned 0 on entry 167
    +entry 167 has inode 5912663, expected 5912794
    ...
    (Run 'diff -u tests/generic/257.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/257.out.bad'  to see the entire diff)
generic/258	 0s
generic/259	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/260	[not run] FITRIM not supported on /var/tmp/fuse-xfstests/check-loopback/scratchdir
generic/261	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/262	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/263	[failed, exit status 1]- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/263.out.bad)
    --- tests/generic/263.out	2018-01-20 14:29:39.091452013 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/263.out.bad	2019-12-08 15:11:11.722037788 +0100
    @@ -1,3 +1,20 @@
     QA output created by 263
     fsx -N 10000 -o 8192 -l 500000 -r PSIZE -t BSIZE -w BSIZE -Z
    -fsx -N 10000 -o 128000 -l 500000 -r PSIZE -t BSIZE -w BSIZE -Z
    +Seed set to 1
    +main: filesystem does not support fallocate mode 0, disabling!
    +main: filesystem does not support fallocate mode FALLOC_FL_KEEP_SIZE, disabling!
    +main: filesystem does not support fallocate mode FALLOC_FL_PUNCH_HOLE | FALLOC_FL_KEEP_SIZE, disabling!
    ...
    (Run 'diff -u tests/generic/263.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/263.out.bad'  to see the entire diff)
generic/264	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/265	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/266	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/267	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/268	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/269	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/270	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/271	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/272	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/273	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/274	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/275	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/276	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/277	[not run] file system doesn't support chattr +A
generic/278	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/279	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/280	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/281	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/282	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/283	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/284	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/285	 1s
generic/286	 2s
generic/287	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/288	[not run] FITRIM not supported on /var/tmp/fuse-xfstests/check-loopback/scratchdir
generic/289	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/290	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/291	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/292	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/293	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/294	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/294.out.bad)
    --- tests/generic/294.out	2018-06-27 21:12:13.648235076 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/294.out.bad	2019-12-08 15:11:31.034122768 +0100
    @@ -1,5 +1,4 @@
     QA output created by 294
     mknod: SCRATCH_MNT/294.test/testnode: File exists
     mkdir: cannot create directory 'SCRATCH_MNT/294.test/testdir': File exists
    -touch: cannot touch 'SCRATCH_MNT/294.test/testtarget': Read-only file system
     ln: creating symbolic link 'SCRATCH_MNT/294.test/testlink': File exists
    ...
    (Run 'diff -u tests/generic/294.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/294.out.bad'  to see the entire diff)
generic/295	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/296	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/297	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/298	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/299	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/300	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/301	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/302	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/303	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/304	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/305	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/306	[failed, exit status 1]- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/306.out.bad)
    --- tests/generic/306.out	2018-01-20 14:29:39.095452023 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/306.out.bad	2019-12-08 15:11:35.062140493 +0100
    @@ -1,25 +1,5 @@
     QA output created by 306
    -== try to create new file
    -touch: cannot touch 'SCRATCH_MNT/this_should_fail': Read-only file system
    -== pwrite to null device
    -wrote 512/512 bytes at offset 0
    -XXX Bytes, X ops; XX:XX:XX.X (XXX YYY/sec and XXX ops/sec)
    -== pread from zero device
    ...
    (Run 'diff -u tests/generic/306.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/306.out.bad'  to see the entire diff)
generic/307	 1s
generic/308	 0s
generic/309	 1s
generic/310	 64s
generic/311	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/312	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/313	 5s
generic/314	 0s
generic/315	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/316	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/317	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/317.out.bad)
    --- tests/generic/317.out	2018-01-20 14:29:39.097452029 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/317.out.bad	2019-12-08 15:12:48.524463754 +0100
    @@ -2,19 +2,19 @@
     From init_user_ns
       File: "$SCRATCH_MNT/file1"
       Size: 0            Filetype: Regular File
    -  Mode: (0644/-rw-r--r--)         Uid: (qa_user)  Gid: (qa_user)
    +  Mode: (0644/-rw-r--r--)         Uid: (0)  Gid: (0)
     From user_ns
       File: "$SCRATCH_MNT/file1"
    ...
    (Run 'diff -u tests/generic/317.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/317.out.bad'  to see the entire diff)
generic/318	 1s
generic/319	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/319.out.bad)
    --- tests/generic/319.out	2018-01-20 14:29:39.097452029 +0100
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/319.out.bad	2019-12-08 15:12:49.966470101 +0100
    @@ -13,7 +13,7 @@
     # owner: root
     # group: root
     user::rwx
    -group::rwx
    +group::r-x
     other::---
     default:user::rwx
    ...
    (Run 'diff -u tests/generic/319.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/319.out.bad'  to see the entire diff)
generic/320	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/321	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/322	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/323	 121s
generic/324	[not run] defragmentation not supported for fstype "fuse.loopback"
generic/325	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/326	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/327	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/328	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/329	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/330	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/331	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/332	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/333	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/334	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/335	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/336	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/337	 1s
generic/338	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/339	 5s
generic/340	 6s
generic/341	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/342	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/343	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/344	 22s
generic/345	 13s
generic/346	 13s
generic/347	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/348	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/352	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/353	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/354	 10s
generic/355	 1s
generic/356	[not run] swapfiles are not supported
generic/357	[not run] swapfiles are not supported
generic/358	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/359	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/360	 1s
generic/361	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/362	[not run] this test requires richacl support on $SCRATCH_DEV
generic/363	[not run] this test requires richacl support on $SCRATCH_DEV
generic/364	[not run] this test requires richacl support on $SCRATCH_DEV
generic/365	[not run] this test requires richacl support on $SCRATCH_DEV
generic/366	[not run] this test requires richacl support on $SCRATCH_DEV
generic/367	[not run] this test requires richacl support on $SCRATCH_DEV
generic/368	[not run] this test requires richacl support on $SCRATCH_DEV
generic/369	[not run] this test requires richacl support on $SCRATCH_DEV
generic/370	[not run] this test requires richacl support on $SCRATCH_DEV
generic/371	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/372	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/373	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/374	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/375	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/375.out.bad)
    --- tests/generic/375.out	2018-06-27 21:12:13.656235105 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/375.out.bad	2019-12-08 15:16:13.345360630 +0100
    @@ -3,15 +3,13 @@
     -rwxrwsrwx
     -rwxrwsrwx
     *** SGID should be cleared (twice)
    --rwxrwxrwx
    --rwxrwxrwx
    +-rwxrwsrwx
    +-rwxrwsrwx
    ...
    (Run 'diff -u tests/generic/375.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/375.out.bad'  to see the entire diff)
generic/376	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/377	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/377.out.bad)
    --- tests/generic/377.out	2018-06-27 21:12:13.656235105 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/377.out.bad	2019-12-08 15:16:13.905363056 +0100
    @@ -1,4 +1,5 @@
     QA output created by 377
    +xattr: security.selinux
     xattr: user.foo
     xattr: user.hello
     xattr: user.ping
    @@ -6,6 +7,7 @@
     listxattr: Numerical result out of range
    ...
    (Run 'diff -u tests/generic/377.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/377.out.bad'  to see the entire diff)
generic/378	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/378.out.bad)
    --- tests/generic/378.out	2018-06-27 21:12:13.656235105 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/378.out.bad	2019-12-08 15:16:14.241364512 +0100
    @@ -1,3 +1,3 @@
     QA output created by 378
    -Permission denied
    -Permission denied
    +You should not see this
    +You should not see this
    ...
    (Run 'diff -u tests/generic/378.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/378.out.bad'  to see the entire diff)
generic/379	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/380	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/381	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/382	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/383	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/384	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/385	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/386	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/387	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/388	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be local device
generic/389	[not run] O_TMPFILE is not supported
generic/390	[not run] fuse.loopback does not support freezing
generic/391	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/392	[not run] fuse.loopback does not support shutdown
generic/393	 1s
generic/394	 0s
generic/395	[not run] No encryption support for fuse.loopback
generic/396	[not run] No encryption support for fuse.loopback
generic/397	[not run] No encryption support for fuse.loopback
generic/398	[not run] No encryption support for fuse.loopback
generic/399	[not run] No encryption support for fuse.loopback
generic/400	[not run] disk quotas not supported by this filesystem type: fuse.loopback
generic/401	 1s
generic/402	[not run] no kernel support for y2038 sysfs switch
generic/403	 1s
generic/404	[not run] xfs_io finsert failed (old kernel/wrong fs?)
generic/405	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/406	 1s
generic/407	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/408	[not run] Dedupe not supported by test filesystem type: fuse.loopback
generic/409	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be local device
generic/410	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be local device
generic/411	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be local device
generic/412	 1s
generic/413	[not run] /var/tmp/fuse-xfstests/check-loopback/scratchdev fuse.loopback does not support -o dax
generic/414	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/415	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/416	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/417	[not run] fuse.loopback does not support shutdown
generic/418	[not run] require /var/tmp/fuse-xfstests/check-loopback/testdev to be valid block disk
generic/419	[not run] No encryption support for fuse.loopback
generic/420	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/421	[not run] No encryption support for fuse.loopback
generic/422	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/423	 0s
generic/424	[not run] file system doesn't support any of /usr/bin/chattr +a/+c/+d/+i
generic/425	[not run] xfs_io fiemap failed (old kernel/wrong fs?)
generic/426	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/426.out.bad)
    --- tests/generic/426.out	2018-06-27 21:12:13.662235128 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/426.out.bad	2019-12-08 15:16:30.597435378 +0100
    @@ -1,5 +1,3077 @@
     QA output created by 426
     test_file_handles TEST_DIR/426-dir -d
     test_file_handles TEST_DIR/426-dir
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/426-dir/file000000) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/426-dir/file000001) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/426-dir/file000002) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/426-dir/file000003) returned 116 incorrectly on a linked file!
    ...
    (Run 'diff -u tests/generic/426.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/426.out.bad'  to see the entire diff)
generic/427	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/428	 1s
generic/429	[not run] No encryption support for fuse.loopback
generic/430	 0s
generic/431	 0s
generic/432	 1s
generic/433	 0s
generic/434	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/434.out.bad)
    --- tests/generic/434.out	2018-06-27 21:12:13.663235131 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/434.out.bad	2019-12-08 15:16:32.486443563 +0100
    @@ -9,6 +9,6 @@
     copy_range: Bad file descriptor
     d41d8cd98f00b204e9800998ecf8427e  TEST_DIR/test-434/copy
     Try to copy to a device
    -copy_range: Invalid argument
    +/var/tmp/fuse-xfstests/check-loopback/testdir/test-434/dev1: Permission denied
     Try to copy to a fifo
     copy_range: Invalid argument
    ...
    (Run 'diff -u tests/generic/434.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/434.out.bad'  to see the entire diff)
generic/435	[not run] No encryption support for fuse.loopback
generic/436	 1s
generic/437	 0s
generic/438	 75s
generic/439	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/440	[not run] No encryption support for fuse.loopback
generic/441	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/443	 0s
generic/444	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/444.out.bad)
    --- tests/generic/444.out	2018-06-27 21:12:13.664235135 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/444.out.bad	2019-12-08 15:17:49.667777956 +0100
    @@ -1,3 +1,3 @@
     QA output created by 444
    -drwxrwsr-x
    -drwxrwsr-x
    +drwxr-sr-x
    +drwxr-sr-x
    ...
    (Run 'diff -u tests/generic/444.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/444.out.bad'  to see the entire diff)
generic/445	 0s
generic/446	[not run] xfs_io fpunch failed (old kernel/wrong fs?)
generic/447	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/448	 0s
generic/449	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/450	[not run] Only test on sector size < half of block size
generic/451	 30s
generic/452	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/452.out.bad)
    --- tests/generic/452.out	2018-06-27 21:12:13.665235139 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/452.out.bad	2019-12-08 15:18:21.638916477 +0100
    @@ -1,3 +1,4 @@
     QA output created by 452
     SCRATCH_MNT/ls_on_scratch
    +_scratch_remount: fuse.loopback does not support any options (wanted: 'ro')
     SCRATCH_MNT/ls_on_scratch
    ...
    (Run 'diff -u tests/generic/452.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/452.out.bad'  to see the entire diff)
generic/453	 1s
generic/454	 1s
generic/455	[not run] This test requires a valid $LOGWRITES_DEV
generic/456	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/457	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/458	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/459	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/460	[not run] This test requires at least 1GB free on /var/tmp/fuse-xfstests/check-loopback/scratchdir to run
generic/461	[not run] fuse.loopback does not support shutdown
generic/462	[not run] /var/tmp/fuse-xfstests/check-loopback/scratchdev fuse.loopback does not support -o dax
generic/463	[not run] Reflink not supported by test filesystem type: fuse.loopback
generic/464	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/464.out.bad)
    --- tests/generic/464.out	2018-06-27 21:12:13.667235146 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/464.out.bad	2019-12-08 15:19:21.798177130 +0100
    @@ -1,2 +1,45534 @@
     QA output created by 464
    +./tests/generic/464: line 59: 'getfile': Too many open files
    +./tests/generic/464: line 59: 'getfile': Too many open files
    +./tests/generic/464: line 59: 'getfile': Too many open files
    +./tests/generic/464: line 59: 'getfile': Too many open files
    +./tests/generic/464: line 59: 'getfile': Too many open files
    +./tests/generic/464: line 59: 'getfile': Too many open files
    ...
    (Run 'diff -u tests/generic/464.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/464.out.bad'  to see the entire diff)
generic/465	 4s
generic/466	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/467	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/467.out.bad)
    --- tests/generic/467.out	2018-06-27 21:12:13.667235146 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/467.out.bad	2019-12-08 15:19:30.331214100 +0100
    @@ -1,9 +1,75 @@
     QA output created by 467
     test_file_handles TEST_DIR/467-dir -dp
     test_file_handles TEST_DIR/467-dir -rp
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/467-dir/file000000) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/467-dir/file000001) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/467-dir/file000002) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/467-dir/file000003) returned 116 incorrectly on a linked file!
    ...
    (Run 'diff -u tests/generic/467.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/467.out.bad'  to see the entire diff)
generic/468	[not run] fuse.loopback does not support shutdown
generic/469	 1s
generic/470	[not run] This test requires a valid $LOGWRITES_DEV
generic/471	[not run] xfs_io pwrite failed (old kernel/wrong fs?)
generic/472	[not run] swapfiles are not supported
generic/474	[not run] fuse.loopback does not support shutdown
generic/475	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/476	 388s
generic/477	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/477.out.bad)
    --- tests/generic/477.out	2018-06-27 21:12:13.669235154 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/477.out.bad	2019-12-08 15:26:02.301912384 +0100
    @@ -1,5 +1,48 @@
     QA output created by 477
     test_file_handles after cycle mount
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/file000000) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/file000001) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/file000002) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/file000003) returned 116 incorrectly on a linked file!
    +open_by_handle(/var/tmp/fuse-xfstests/check-loopback/testdir/file000004) returned 116 incorrectly on a linked file!
    ...
    (Run 'diff -u tests/generic/477.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/477.out.bad'  to see the entire diff)
generic/478	 8s
generic/479	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/480	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/481	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/482	[not run] This test requires a valid $LOGWRITES_DEV
generic/483	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/484	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/484.out.bad)
    --- tests/generic/484.out	2018-06-27 21:12:13.676235180 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/484.out.bad	2019-12-08 15:26:11.865953821 +0100
    @@ -1,2 +1,3 @@
     QA output created by 484
    +record lock is not preserved across execve(2)
     Silence is golden
    ...
    (Run 'diff -u tests/generic/484.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/484.out.bad'  to see the entire diff)
generic/485	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/486	- output mismatch (see /home/jakob.donotbackup/code/fuse-xfstests/results//generic/486.out.bad)
    --- tests/generic/486.out	2018-06-27 21:12:13.676235180 +0200
    +++ /home/jakob.donotbackup/code/fuse-xfstests/results//generic/486.out.bad	2019-12-08 15:26:12.658957257 +0100
    @@ -1,2 +1,3 @@
     QA output created by 486
    +Attribute "selinux" has a NNNN byte value for SCRATCH_MNT/hello
     Attribute "world" has a NNNN byte value for SCRATCH_MNT/hello
    ...
    (Run 'diff -u tests/generic/486.out /home/jakob.donotbackup/code/fuse-xfstests/results//generic/486.out.bad'  to see the entire diff)
generic/487	[not run] This test requires a valid $SCRATCH_LOGDEV
generic/488	[not run] Filesystem fuse.loopback not supported in _scratch_mkfs_sized
generic/489	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/490	 0s
generic/491	[not run] fuse.loopback does not support freezing
generic/492	[not run] xfs_io label support is missing (missing syscall?)
generic/493	[not run] swapfiles are not supported
generic/494	[not run] swapfiles are not supported
generic/495	[not run] swapfiles are not supported
generic/496	[not run] swapfiles are not supported
generic/497	[not run] swapfiles are not supported
generic/498	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/499	[not run] xfs_io fcollapse failed (old kernel/wrong fs?)
generic/500	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/501	[not run] Reflink not supported by scratch filesystem type: fuse.loopback
generic/502	[not run] require /var/tmp/fuse-xfstests/check-loopback/scratchdev to be valid block disk
generic/503	[not run] xfs_io falloc failed (old kernel/wrong fs?)
generic/504	 0s
shared/001	[not run] not suitable for this filesystem type: fuse.loopback
shared/002	[not run] not suitable for this filesystem type: fuse.loopback
shared/003	[not run] not suitable for this filesystem type: fuse.loopback
shared/004	[not run] not suitable for this filesystem type: fuse.loopback
shared/006	[not run] not suitable for this filesystem type: fuse.loopback
shared/008	[not run] not suitable for this filesystem type: fuse.loopback
shared/009	[not run] not suitable for this filesystem type: fuse.loopback
shared/010	[not run] not suitable for this filesystem type: fuse.loopback
shared/032	[not run] not suitable for this filesystem type: fuse.loopback
shared/272	[not run] not suitable for this filesystem type: fuse.loopback
shared/289	[not run] not suitable for this filesystem type: fuse.loopback
shared/298	[not run] not suitable for this filesystem type: fuse.loopback

Ran: generic/001 generic/002 generic/003 generic/004 generic/005
generic/006 generic/007 generic/008 generic/009 generic/010
generic/011 generic/012 generic/013 generic/014 generic/015
generic/016 generic/017 generic/018 generic/020 generic/021
generic/022 generic/023 generic/024 generic/025 generic/026
generic/027 generic/028 generic/029 generic/030 generic/031
generic/032 generic/033 generic/034 generic/035 generic/036
generic/037 generic/038 generic/039 generic/040 generic/041
generic/043 generic/044 generic/045 generic/046 generic/047
generic/048 generic/049 generic/050 generic/051 generic/052
generic/053 generic/054 generic/055 generic/056 generic/057
generic/058 generic/059 generic/060 generic/061 generic/062
generic/063 generic/064 generic/065 generic/066 generic/067
generic/068 generic/069 generic/070 generic/071 generic/072
generic/073 generic/074 generic/075 generic/076 generic/077
generic/078 generic/079 generic/080 generic/081 generic/082
generic/083 generic/084 generic/085 generic/086 generic/087
generic/088 generic/089 generic/090 generic/091 generic/092
generic/093 generic/094 generic/095 generic/096 generic/097
generic/098 generic/099 generic/100 generic/101 generic/102
generic/103 generic/104 generic/105 generic/106 generic/107
generic/108 generic/109 generic/110 generic/111 generic/112
generic/113 generic/114 generic/115 generic/116 generic/117
generic/118 generic/119 generic/120 generic/121 generic/122
generic/123 generic/124 generic/126 generic/127 generic/128
generic/129 generic/130 generic/131 generic/132 generic/133
generic/134 generic/135 generic/136 generic/137 generic/138
generic/139 generic/140 generic/141 generic/142 generic/143
generic/144 generic/145 generic/146 generic/147 generic/148
generic/149 generic/150 generic/151 generic/152 generic/153
generic/154 generic/155 generic/156 generic/157 generic/158
generic/159 generic/160 generic/161 generic/162 generic/163
generic/164 generic/165 generic/166 generic/167 generic/168
generic/169 generic/170 generic/171 generic/172 generic/173
generic/174 generic/175 generic/176 generic/177 generic/178
generic/179 generic/180 generic/181 generic/182 generic/183
generic/184 generic/185 generic/186 generic/187 generic/188
generic/189 generic/190 generic/191 generic/192 generic/193
generic/194 generic/195 generic/196 generic/197 generic/198
generic/199 generic/200 generic/201 generic/202 generic/203
generic/204 generic/205 generic/206 generic/207 generic/208
generic/209 generic/210 generic/211 generic/212 generic/213
generic/214 generic/215 generic/216 generic/217 generic/218
generic/219 generic/220 generic/221 generic/222 generic/223
generic/224 generic/225 generic/226 generic/227 generic/228
generic/229 generic/230 generic/231 generic/232 generic/233
generic/234 generic/235 generic/236 generic/237 generic/238
generic/239 generic/240 generic/241 generic/242 generic/243
generic/244 generic/245 generic/246 generic/247 generic/248
generic/249 generic/250 generic/252 generic/253 generic/254
generic/255 generic/256 generic/257 generic/258 generic/259
generic/260 generic/261 generic/262 generic/263 generic/264
generic/265 generic/266 generic/267 generic/268 generic/269
generic/270 generic/271 generic/272 generic/273 generic/274
generic/275 generic/276 generic/277 generic/278 generic/279
generic/280 generic/281 generic/282 generic/283 generic/284
generic/285 generic/286 generic/287 generic/288 generic/289
generic/290 generic/291 generic/292 generic/293 generic/294
generic/295 generic/296 generic/297 generic/298 generic/299
generic/300 generic/301 generic/302 generic/303 generic/304
generic/305 generic/306 generic/307 generic/308 generic/309
generic/310 generic/311 generic/312 generic/313 generic/314
generic/315 generic/316 generic/317 generic/318 generic/319
generic/320 generic/321 generic/322 generic/323 generic/324
generic/325 generic/326 generic/327 generic/328 generic/329
generic/330 generic/331 generic/332 generic/333 generic/334
generic/335 generic/336 generic/337 generic/338 generic/339
generic/340 generic/341 generic/342 generic/343 generic/344
generic/345 generic/346 generic/347 generic/348 generic/352
generic/353 generic/354 generic/355 generic/356 generic/357
generic/358 generic/359 generic/360 generic/361 generic/362
generic/363 generic/364 generic/365 generic/366 generic/367
generic/368 generic/369 generic/370 generic/371 generic/372
generic/373 generic/374 generic/375 generic/376 generic/377
generic/378 generic/379 generic/380 generic/381 generic/382
generic/383 generic/384 generic/385 generic/386 generic/387
generic/388 generic/389 generic/390 generic/391 generic/392
generic/393 generic/394 generic/395 generic/396 generic/397
generic/398 generic/399 generic/400 generic/401 generic/402
generic/403 generic/404 generic/405 generic/406 generic/407
generic/408 generic/409 generic/410 generic/411 generic/412
generic/413 generic/414 generic/415 generic/416 generic/417
generic/418 generic/419 generic/420 generic/421 generic/422
generic/423 generic/424 generic/425 generic/426 generic/427
generic/428 generic/429 generic/430 generic/431 generic/432
generic/433 generic/434 generic/435 generic/436 generic/437
generic/438 generic/439 generic/440 generic/441 generic/443
generic/444 generic/445 generic/446 generic/447 generic/448
generic/449 generic/450 generic/451 generic/452 generic/453
generic/454 generic/455 generic/456 generic/457 generic/458
generic/459 generic/460 generic/461 generic/462 generic/463
generic/464 generic/465 generic/466 generic/467 generic/468
generic/469 generic/470 generic/471 generic/472 generic/474
generic/475 generic/476 generic/477 generic/478 generic/479
generic/480 generic/481 generic/482 generic/483 generic/484
generic/485 generic/486 generic/487 generic/488 generic/489
generic/490 generic/491 generic/492 generic/493 generic/494
generic/495 generic/496 generic/497 generic/498 generic/499
generic/500 generic/501 generic/502 generic/503 generic/504 shared/001
shared/002 shared/003 shared/004 shared/006 shared/008 shared/009
shared/010 shared/032 shared/272 shared/289 shared/298

Not run: generic/003 generic/004 generic/008 generic/009 generic/012
generic/015 generic/016 generic/017 generic/018 generic/021
generic/022 generic/026 generic/027 generic/031 generic/032
generic/033 generic/034 generic/038 generic/039 generic/040
generic/041 generic/043 generic/044 generic/045 generic/046
generic/047 generic/048 generic/049 generic/050 generic/051
generic/052 generic/054 generic/055 generic/056 generic/057
generic/058 generic/059 generic/060 generic/061 generic/063
generic/064 generic/065 generic/066 generic/067 generic/068
generic/071 generic/072 generic/073 generic/076 generic/077
generic/078 generic/079 generic/081 generic/082 generic/083
generic/085 generic/086 generic/090 generic/092 generic/094
generic/095 generic/096 generic/101 generic/102 generic/103
generic/104 generic/106 generic/107 generic/108 generic/110
generic/111 generic/114 generic/115 generic/116 generic/118
generic/119 generic/120 generic/121 generic/122 generic/134
generic/136 generic/137 generic/138 generic/139 generic/140
generic/142 generic/143 generic/144 generic/145 generic/146
generic/147 generic/148 generic/149 generic/150 generic/151
generic/152 generic/153 generic/154 generic/155 generic/156
generic/157 generic/158 generic/159 generic/160 generic/161
generic/162 generic/163 generic/164 generic/165 generic/166
generic/167 generic/168 generic/170 generic/171 generic/172
generic/173 generic/174 generic/175 generic/176 generic/177
generic/178 generic/179 generic/180 generic/181 generic/182
generic/183 generic/185 generic/186 generic/187 generic/188
generic/189 generic/190 generic/191 generic/192 generic/194
generic/195 generic/196 generic/197 generic/199 generic/200
generic/201 generic/202 generic/203 generic/204 generic/205
generic/206 generic/213 generic/214 generic/216 generic/217
generic/218 generic/219 generic/220 generic/222 generic/223
generic/224 generic/225 generic/226 generic/227 generic/228
generic/229 generic/230 generic/231 generic/232 generic/233
generic/234 generic/235 generic/238 generic/240 generic/242
generic/243 generic/244 generic/250 generic/252 generic/253
generic/254 generic/255 generic/256 generic/259 generic/260
generic/261 generic/262 generic/264 generic/265 generic/266
generic/267 generic/268 generic/269 generic/270 generic/271
generic/272 generic/273 generic/274 generic/275 generic/276
generic/277 generic/278 generic/279 generic/280 generic/281
generic/282 generic/283 generic/284 generic/287 generic/288
generic/289 generic/290 generic/291 generic/292 generic/293
generic/295 generic/296 generic/297 generic/298 generic/299
generic/300 generic/301 generic/302 generic/303 generic/304
generic/305 generic/311 generic/312 generic/315 generic/316
generic/320 generic/321 generic/322 generic/324 generic/325
generic/326 generic/327 generic/328 generic/329 generic/330
generic/331 generic/332 generic/333 generic/334 generic/335
generic/336 generic/338 generic/341 generic/342 generic/343
generic/347 generic/348 generic/352 generic/353 generic/356
generic/357 generic/358 generic/359 generic/361 generic/362
generic/363 generic/364 generic/365 generic/366 generic/367
generic/368 generic/369 generic/370 generic/371 generic/372
generic/373 generic/374 generic/376 generic/379 generic/380
generic/381 generic/382 generic/383 generic/384 generic/385
generic/386 generic/387 generic/388 generic/389 generic/390
generic/391 generic/392 generic/395 generic/396 generic/397
generic/398 generic/399 generic/400 generic/402 generic/404
generic/405 generic/407 generic/408 generic/409 generic/410
generic/411 generic/413 generic/414 generic/415 generic/416
generic/417 generic/418 generic/419 generic/420 generic/421
generic/422 generic/424 generic/425 generic/427 generic/429
generic/435 generic/439 generic/440 generic/441 generic/446
generic/447 generic/449 generic/450 generic/455 generic/456
generic/457 generic/458 generic/459 generic/460 generic/461
generic/462 generic/463 generic/466 generic/468 generic/470
generic/471 generic/472 generic/474 generic/475 generic/479
generic/480 generic/481 generic/482 generic/483 generic/485
generic/487 generic/488 generic/489 generic/491 generic/492
generic/493 generic/494 generic/495 generic/496 generic/497
generic/498 generic/499 generic/500 generic/501 generic/502
generic/503 shared/001 shared/002 shared/003 shared/004 shared/006
shared/008 shared/009 shared/010 shared/032 shared/272 shared/289
shared/298

Failures: generic/001 generic/035 generic/062 generic/087 generic/088
generic/089 generic/099 generic/123 generic/126 generic/128
generic/184 generic/193 generic/237 generic/257 generic/263
generic/294 generic/306 generic/317 generic/319 generic/375
generic/377 generic/378 generic/426 generic/434 generic/444
generic/452 generic/464 generic/467 generic/477 generic/484
generic/486 Failed 31 of 507 tests

Runtime was 2865 seconds, exit code 1
1
```
