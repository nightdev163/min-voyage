src/
├── app/                    # Next.js 路由、API Route
│   └── api/
│       └── telegram/
│           └── bind/
│               └── route.ts
│
├── modules/                # 业务模块
│   ├── telegram/
│   │   ├── services/
│   │   │   └── create-binding-challenge-for-user.service.ts
│   │   ├── repositories/
│   │   └── ...
│   │
│   ├── user/
│   └── alert/
│
└── infrastructure/         # DB、外部服务等
    └── schema/