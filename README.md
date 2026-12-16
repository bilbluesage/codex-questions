# Product Catalog Service

A Spring Boot application that manages products, processes orders, and generates reports. This application demonstrates common Java patterns that can benefit from performance optimization using `AWS/java-performance-optimization`.

## Performance Patterns Included

| # | Pattern | Location | JFR Signal |
|---|---------|----------|------------|
| 1 | Regex compiled in hot method | `isValidProductId()` | CPU hotspot in `Pattern.compile` |
| 2 | `containsKey()` + `get()` double lookup | `getProduct()` | Extra HashMap traversals |
| 3 | String concatenation in loop | `generateReport()` | Excessive allocation, GC pressure |
| 4 | Autoboxing in numeric loop | `calculateTotalValue()` | Object allocation in hot loop |
| 5 | `String.matches()` in stream filter | `searchByCategory()` | CPU hotspot, regex per element |
| 6 | `synchronized` block on method | `updateInventory()` | Lock contention under concurrent load |

## Running

```bash
mvn clean package -DskipTests
java -jar target/product-catalog-service-1.0.0.jar
```

## Endpoints

- `GET /api/products` — List first 50 products
- `GET /api/products/{id}` — Get single product (validates ID format)
- `GET /api/orders/process` — Process 200 orders (triggers concat + sync patterns)
- `GET /api/reports/summary` — Generate summary (triggers all patterns)

## Recording JFR

```bash
APP_PID=$(jcmd | grep "product-catalog-service" | awk '{print $1}')
jcmd $APP_PID JFR.start name=profile duration=60s filename=recording.jfr settings=profile
```

## Using with AWS Transform

```bash
atx custom def exec \
  -n AWS/java-performance-optimization \
  -p . \
  -c "mvn clean compile" \
  -g "jfrFile: recording.jfr" \
  -t
```
