# CLAUDE.md — AI Assistant Guide for Petstore_APIAutomation

## Project Overview

This is a **Postman/Newman-based API test automation suite** for the [Swagger Petstore v2 API](https://petstore.swagger.io/v2). It contains a Postman collection with 19 API requests and 139 test assertions covering pet, user, and store operations.

This is **not** a traditional application codebase — there is no source code to compile. The project consists of Postman collection JSON files executed via the Newman CLI runner.

## Repository Structure

```
Petstore_APIAutomation/
├── CLAUDE.md                                          # This file
├── README.md                                          # Project documentation
├── petcollection.postman_collection.json              # Main Postman test collection (19 requests, 139 assertions)
├── PetEnv.postman_environment.json                    # Environment config (baseurl variable)
├── run.bat                                            # Newman test execution script
└── petcollection-2023-09-28-18-13-32-705-0.html      # Generated HTML test report (artifact)
```

## Key Files

| File | Purpose |
|------|---------|
| `petcollection.postman_collection.json` | The main test collection — all API requests, test scripts, and assertions live here |
| `PetEnv.postman_environment.json` | Environment variables; currently defines `baseurl` = `https://petstore.swagger.io/v2` |
| `run.bat` | Executes the collection via Newman with CLI and htmlextra reporters |

## How to Run Tests

### Prerequisites

- **Node.js** installed
- **Newman** installed globally: `npm install -g newman`
- **htmlextra reporter** installed: `npm install -g newman-reporter-htmlextra`

### Execution

```bash
newman run petcollection.postman_collection.json -e PetEnv.postman_environment.json --reporters=cli,htmlextra
```

Or on Windows:
```bash
run.bat
```

This produces:
- Console output (CLI reporter)
- An HTML report file in the project root (htmlextra reporter)

## Test Organization

The Postman collection is organized into **3 folders**:

### Pets (7 requests, ~52 assertions)
| # | Request | Method | Endpoint | Assertions |
|---|---------|--------|----------|------------|
| 1 | Addpet | POST | `/pet` | 27 |
| 2 | findpet | GET | `/pet/findByStatus` | 7 |
| 3 | uploadImage | POST | `/pet/{petId}/uploadImage` | 1 |
| 4 | Updatepet | PUT | `/pet` | 15 |
| 5 | findpetbyID | GET | `/pet/{petId}` | 1 |
| 6 | updatepetwithformdata | POST | `/pet/{petId}` | 1 |
| 7 | Deletepet | DELETE | `/pet/{petId}` | 1 |

### Users (8 requests, ~32 assertions)
| # | Request | Method | Endpoint | Assertions |
|---|---------|--------|----------|------------|
| 1 | CreateUser | POST | `/user` | 10 |
| 2 | ArrayofUsers | POST | `/user/createWithArray` | 10 |
| 3 | ListofUsers | POST | `/user/createWithList` | 10 |
| 4 | logUser | GET | `/user/login` | 1 |
| 5 | GetUserName | GET | `/user/{username}` | 1 |
| 6 | UserLogout | GET | `/user/logout` | 1 |
| 7 | UpdateUser | PUT | `/user/{username}` | 0 |
| 8 | DeleteUser | DELETE | `/user/{username}` | 0 |

### Store (4 requests, ~53 assertions)
| # | Request | Method | Endpoint | Assertions |
|---|---------|--------|----------|------------|
| 1 | placeOrder | POST | `/store/order` | 21 |
| 2 | Inventory | GET | `/store/inventory` | 19 |
| 3 | OrderId | GET | `/store/order/{orderId}` | 9 |
| 4 | DeleteOrder | DELETE | `/store/order/{orderId}` | 4 |

## Test Assertion Patterns

Tests are written in JavaScript using Postman's built-in Chai assertion library. Common patterns:

```javascript
// Status code validation (most common)
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// Schema property validation
pm.test("Has required property", function () {
    pm.expect(JSON.parse(responseBody)).to.have.property("id");
});

// Value equality
pm.test("Value matches expected", function () {
    pm.expect(jsonData.name).to.equal("doggie");
});

// Type checking
pm.test("Field is correct type", function () {
    pm.expect(typeof jsonData.id).to.equal("number");
});

// Null checks
pm.test("Field is not null", function () {
    pm.expect(jsonData.id).to.not.equal(null);
});
```

## Environment Configuration

The single environment file (`PetEnv.postman_environment.json`) defines:

- **`baseurl`**: `https://petstore.swagger.io/v2` — all requests reference this as `{{baseurl}}`

To test against a different environment, update this value or create a new environment file.

## Development Conventions

### When modifying the Postman collection JSON:

1. **Do not manually edit** the collection JSON unless necessary — prefer using Postman's UI and re-exporting.
2. If manual edits are required, preserve the Postman Collection v2.1.0 schema structure.
3. Each request lives under `item` arrays nested within folder `item` arrays.
4. Test scripts are in `event` arrays with `listen: "test"` on each request.
5. Pre-request scripts use `listen: "prerequest"`.

### When adding new tests:

- Follow the existing naming convention: `{number}-{DescriptiveName}` (e.g., `1-Addpet`, `2-findpet`)
- Include at minimum a status code assertion for every request
- For POST/PUT requests, validate response schema properties and data types
- Use the `{{baseurl}}` environment variable for all endpoint URLs

### Naming conventions:

- Folder names: PascalCase plural nouns (`Pets`, `Users`, `Store`)
- Request names: Number prefix + camelCase description (`1-Addpet`, `2-findpet`)
- Test names: Descriptive English strings (`"Status code is 200"`, `"id is not null"`)

## Known Gaps

- **UpdateUser** and **DeleteUser** requests have no test assertions
- No negative test scenarios (4xx/5xx responses)
- No pre-request scripts for test data setup/teardown
- No data-driven testing with external data files
- The `README.md` references `npm install` / `npm start` which do not apply — tests are run via Newman

## API Under Test

- **API**: Swagger Petstore v2
- **Base URL**: `https://petstore.swagger.io/v2`
- **Swagger Spec**: `https://petstore.swagger.io/v2/swagger.json`
- **Type**: Public demo API (no authentication required for most endpoints)
