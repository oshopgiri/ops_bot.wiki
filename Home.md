# CI/CD FAQ

- [Deploy](Deploy)
- [Fetch Logs](Fetch-Logs)
- [RDS Whitelist IP WP Production](RDS-Whitelist-IP-(WP-Production))
- [Update Instance Type](Update-Instance-Type)
- Rotate AWS Access Keys
  - Actions - Scheduled: every Sunday 00:00 UTC
  - S3


# Automated Operations

|           | Deploy | Fetch Logs | RDS Whitelist IP | Update Instance Type |
| --------- | ------ | ---------- | ---------------- | -------------------- |
| Regportal | ✅     | ✅         | 🚫              | ⏳                   |
| MapCRM    | ✅     | ✅         | 🚫              | 🚧                   |
| CRM       | ✅     | ✅         | 🚫              | ⏳                   |
| Wordpress | ✅     | ✅         | 🏭              | ⏳                   |

| Rotate AWS Access Keys |    | 
|------------------------|----|
| Actions                | ✅ |
| S3                     | ⏳ |

| Status           | Legend  |
| ---------------- | ------- |
| Pending          | ⏳     |
| Staging only     | 🚧     |
| Production only  | 🏭     |
| All environments | ✅     |
| Not applicable   | 🚫     | 
