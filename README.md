file stucture for the 
betanet c libary implemention bounty project 

betanet-c/
│
├── include/
│   ├── betanet.h         # Master include
│   ├── l0_media.h
│   ├── l1_path.h
│   ├── l2_htx.h
│   ├── l3_overlay.h
│   ├── l4_privacy.h
│   ├── l5_naming.h
│   ├── l6_payments.h
│   ├── l7_governance.h
│   ├── crypto.h
│   └── util.h
│
├── src/
│   ├── l0_media.c
│   ├── l1_path.c
│   ├── l2_htx.c
│   ├── l3_overlay.c
│   ├── l4_privacy.c
│   ├── l5_naming.c
│   ├── l6_payments.c
│   ├── l7_governance.c
│   ├── crypto.c
│   └── util.c
│
├── tests/
│   └── compliance_tests.c
│
├── CMakeLists.txt
└── README.md
