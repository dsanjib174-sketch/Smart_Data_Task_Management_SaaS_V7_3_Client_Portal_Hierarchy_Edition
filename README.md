# Smart Data Task Management SaaS V7.3

## Client Portal & Hierarchy Edition

Features:
- Individual tenant dashboard
- Client Admin employee user creation
- Email or User ID login
- Trial/free plan supports 6 active users
- Plan-wise user limits
- Reporting Manager and Escalation Manager hierarchy
- Client Admin sees all company data
- Manager sees direct and indirect reportees
- Employee sees own created/assigned tasks
- Tenant-specific SLA, KPI and escalation analytics
- CSV/Excel export and presentation/PDF print view
- Role-specific client navigation
- Strict tenant filtering

## Render Build Command
```bash
npm install && npx prisma generate && npx prisma db push --accept-data-loss && npm run seed
```

## Start Command
```bash
npm start
```

For production with real data, replace `db push --accept-data-loss` with versioned Prisma migrations.
