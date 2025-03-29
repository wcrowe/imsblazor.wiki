# IIS Deployment Guide (Stored Procedure Edition)

## ✅ Prerequisites
- Windows Server with IIS
- .NET 8 Hosting Bundle installed
- SQL Server with `LoggingDB` and `imsblazor`
- Windows Authentication enabled

---

## 🔧 Deployment Steps

### 1. Publish Locally
```bash
dotnet publish -c Release -o ./publish
