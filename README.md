# Restful Booker API Testing Framework

A complete API test automation framework built with Postman and Newman, 
integrated with GitHub Actions and Jenkins CI/CD pipeline.

## 🛠️ Tech Stack
- **Postman** — API test collection with 30+ assertions
- **Newman** — Command line collection runner
- **GitHub Actions** — Cloud CI/CD (auto-runs on every push)
- **Jenkins** — Local CI/CD pipeline
- **newman-reporter-htmlextra** — HTML test reports

## 📁 Project Structure
```
restful-booker-api-testing/
├── Restful Booker Testing.postman_collection.json
├── Restful booker environment.postman_environment.json
├── TestReport.html
└── .github/
    └── workflows/
        └── newman-tests.yml
```

## 🧪 Test Coverage
| Folder | Requests | Assertions |
|---|---|---|
| Auth | 1 | 2 |
| Bookings | 6 | 22 |
| Negative Tests | 2 | 5 |
| **Total** | **9** | **30** |

## ✨ Key Features
- **Auth token chaining** — Login auto-saves token for all requests
- **Request chaining** — Create booking saves ID for Update/Delete
- **Negative testing** — 404 and bad credentials scenarios
- **Auto token refresh** — Pre-request script refreshes token automatically
- **HTML Reports** — Beautiful dashboard generated after every run

## 🚀 How to Run Locally

### Prerequisites
- Node.js installed
- Newman installed: `npm install -g newman newman-reporter-htmlextra`

### Run tests
```bash
newman run "Restful Booker Testing.postman_collection.json" \
  -e "Restful booker environment.postman_environment.json"
```

### Generate HTML report
```bash
newman run "Restful Booker Testing.postman_collection.json" \
  -e "Restful booker environment.postman_environment.json" \
  -r htmlextra --reporter-htmlextra-export TestReport.html
```

## ✅ CI/CD Pipeline
- **GitHub Actions** — Triggers automatically on every push to main
- **Jenkins** — Pipeline pulls from GitHub, runs Newman, archives HTML report

## 📊 Test Results
![GitHub Actions](https://github.com/sgr111/restful-booker-api-testing/actions/workflows/newman-tests.yml/badge.svg)
