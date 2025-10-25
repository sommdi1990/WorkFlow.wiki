# Troubleshooting Guide

## Common Issues

### 1. Database Connection Issues

**Problem:** Cannot connect to CockroachDB
```bash
Error: Connection refused
```

**Solution:**
```bash
# Check if CockroachDB is running
docker ps | grep cockroachdb

# Check logs
docker logs workflow-cockroachdb

# Restart database
docker-compose restart cockroachdb
```

### 2. Frontend Build Issues

**Problem:** Frontend build fails
```bash
npm ERR! peer dep missing
```

**Solution:**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install

# Check Node.js version
node --version  # Should be 18+
```

### 3. Backend Startup Issues

**Problem:** Spring Boot fails to start
```bash
Caused by: java.sql.SQLException: Connection refused
```

**Solution:**
```bash
# Check database connectivity
docker exec -it workflow-cockroachdb cockroach sql --insecure

# Check application logs
docker logs workflow-backend

# Verify database exists
docker exec -it workflow-cockroachdb cockroach sql --insecure -e "SHOW DATABASES;"
```

### 4. CORS Issues

**Problem:** Frontend cannot access backend API
```bash
Access to XMLHttpRequest blocked by CORS policy
```

**Solution:**
```yaml
# In application.yml
spring:
  web:
    cors:
      allowed-origins: http://localhost:3000
      allowed-methods: GET,POST,PUT,DELETE,OPTIONS
      allowed-headers: "*"
```

## Performance Optimization

### Database Optimization

1. **Add Indexes**
   ```sql
   CREATE INDEX idx_workflow_instances_status ON workflow_instances(status);
   CREATE INDEX idx_workflow_executions_instance ON workflow_executions(workflow_instance_id);
   ```

2. **Connection Pooling**
   ```yaml
   spring:
     datasource:
       hikari:
         maximum-pool-size: 20
         minimum-idle: 5
   ```

### Frontend Optimization

1. **Code Splitting**
   ```typescript
   const LazyComponent = React.lazy(() => import('./LazyComponent'));
   ```

2. **Bundle Analysis**
   ```bash
   npm install -g webpack-bundle-analyzer
   npm run build
   webpack-bundle-analyzer build/static/js/*.js
   ```

## Monitoring and Logging

### Application Monitoring

1. **Health Checks**
   ```bash
   curl http://localhost:8080/actuator/health
   ```

2. **Metrics**
   ```bash
   curl http://localhost:8080/actuator/metrics
   ```

### Logging Configuration

```yaml
logging:
  level:
    com.workflow: DEBUG
    org.springframework.web: DEBUG
    org.hibernate.SQL: DEBUG
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} - %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
```

## Development Issues

### Backend Won't Start
```bash
# Check Java version
java -version

# Check Maven version
mvn -version

# Check database connectivity
docker exec -it cockroachdb-dev cockroach sql --insecure -e "SELECT 1;"

# Check port availability
netstat -tulpn | grep :8080
```

### Frontend Won't Start
```bash
cd frontend

# Check Node.js version
node --version

# Check npm version
npm --version

# Clear cache
rm -rf node_modules package-lock.json
npm install

# Check port availability
netstat -tulpn | grep :3000
```

### Database Connection Issues
```bash
# Check CockroachDB status
docker ps | grep cockroachdb

# Check database logs
docker logs cockroachdb-dev

# Test connection
docker exec -it cockroachdb-dev cockroach sql --insecure -e "SHOW DATABASES;"
```

## Support Resources

For additional support and documentation:

1. **API Documentation:** http://localhost:8080/swagger-ui.html
2. **Database Admin:** http://localhost:8080 (CockroachDB UI)
3. **Application Health:** http://localhost:8080/actuator/health
4. **Development Guide:** [Development](Development)
5. **Quick Start:** [Quickstart](Quickstart)
