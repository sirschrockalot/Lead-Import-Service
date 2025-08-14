# Lead Import Service Migration Guide

This guide outlines the process of migrating the Lead Import Service from the main Presidential Digs CRM repository to its own dedicated GitHub repository with CI/CD pipeline.

## 🎯 Migration Overview

### What's Being Migrated
- Lead Import Service (NestJS microservice)
- All related API endpoints and business logic
- Database schemas and models
- File processing and validation logic
- Import/export functionality
- Health checks and monitoring

### What's NOT Being Migrated
- Frontend components (remain in main CRM repo)
- Authentication service (remains in main CRM repo)
- Other microservices (remain in main CRM repo)

## 📋 Pre-Migration Checklist

### 1. Repository Setup
- [ ] Create new GitHub repository: `presidential-digs/lead-import-service`
- [ ] Set up repository permissions and access controls
- [ ] Configure branch protection rules
- [ ] Set up required GitHub secrets

### 2. Environment Configuration
- [ ] Set up staging environment
- [ ] Set up production environment
- [ ] Configure MongoDB connections
- [ ] Configure Redis connections
- [ ] Set up monitoring and logging

### 3. CI/CD Setup
- [ ] Configure GitHub Actions workflows
- [ ] Set up Docker registry access
- [ ] Configure Kubernetes deployments
- [ ] Set up monitoring and alerting

## 🚀 Migration Steps

### Step 1: Create New Repository

1. **Create GitHub Repository**
   ```bash
   # Create new repository on GitHub
   # Repository name: presidential-digs/lead-import-service
   # Description: Lead Import/Export Service for Presidential Digs CRM
   # Visibility: Private
   # Initialize with README: Yes
   ```

2. **Clone and Setup**
   ```bash
   git clone https://github.com/presidential-digs/lead-import-service.git
   cd lead-import-service
   ```

### Step 2: Copy Service Code

1. **Copy Service Files**
   ```bash
   # From the main CRM repository
   cp -r src/lead-import-service/* ./
   ```

2. **Update Package Configuration**
   ```bash
   # Update package.json with new repository details
   # Update dependencies and scripts
   npm install
   ```

3. **Copy Configuration Files**
   ```bash
   # Copy Docker and Kubernetes configurations
   cp -r k8s/ ./
   cp docker-compose.yml ./
   cp Dockerfile ./
   ```

### Step 3: Update Dependencies

1. **Remove Unnecessary Dependencies**
   ```bash
   # Remove dependencies that are shared with main CRM
   npm uninstall @nestjs/passport @nestjs/jwt
   ```

2. **Add Service-Specific Dependencies**
   ```bash
   # Add monitoring and performance dependencies
   npm install winston winston-daily-rotate-file prom-client bull ioredis
   ```

3. **Update Development Dependencies**
   ```bash
   # Add testing and CI/CD dependencies
   npm install --save-dev autocannon artillery newman
   ```

### Step 4: Configure Environment Variables

1. **Create Environment Files**
   ```bash
   cp env.example .env
   cp env.example .env.staging
   cp env.example .env.production
   ```

2. **Update Environment Variables**
   ```bash
   # Update MongoDB connection strings
   # Update Redis connection strings
   # Update API keys and secrets
   # Update external service URLs
   ```

### Step 5: Update API Endpoints

1. **Update Base URLs**
   ```bash
   # Update all API endpoints to use new service URL
   # Update CORS configuration
   # Update authentication middleware
   ```

2. **Update Service Discovery**
   ```bash
   # Update service registration
   # Update health check endpoints
   # Update monitoring endpoints
   ```

### Step 6: Configure CI/CD Pipeline

1. **Set Up GitHub Secrets**
   ```bash
   # Add the following secrets to the repository:
   # - MONGODB_URI_STAGING
   # - MONGODB_URI_PRODUCTION
   # - REDIS_URL_STAGING
   # - REDIS_URL_PRODUCTION
   # - API_KEY
   # - SLACK_WEBHOOK_URL
   # - SNYK_TOKEN
   ```

2. **Configure GitHub Actions**
   ```bash
   # The CI/CD workflows are already configured
   # They will run automatically on push/PR
   ```

### Step 7: Update Main CRM Repository

1. **Remove Service Code**
   ```bash
   # From the main CRM repository
   rm -rf src/lead-import-service/
   ```

2. **Update API Calls**
   ```bash
   # Update frontend to call new service URL
   # Update any direct imports
   # Update service discovery
   ```

3. **Update Documentation**
   ```bash
   # Update README files
   # Update API documentation
   # Update deployment guides
   ```

## 🔧 Configuration Updates

### Frontend Configuration

Update the frontend to call the new service:

```typescript
// src/frontend/services/leadImportService.ts
const LEAD_IMPORT_SERVICE_URL = process.env.NEXT_PUBLIC_LEAD_IMPORT_SERVICE_URL || 'http://localhost:3000';

export class LeadImportService {
  private baseUrl = LEAD_IMPORT_SERVICE_URL;
  
  async importLeads(file: File, options: ImportOptions) {
    const formData = new FormData();
    formData.append('file', file);
    
    const response = await fetch(`${this.baseUrl}/leads/import-export/import`, {
      method: 'POST',
      body: formData,
      headers: {
        'Authorization': `Bearer ${this.getAuthToken()}`,
      },
    });
    
    return response.json();
  }
}
```

### Environment Variables

Update the main CRM repository environment variables:

```bash
# .env.local
NEXT_PUBLIC_LEAD_IMPORT_SERVICE_URL=http://localhost:3000

# .env.production
NEXT_PUBLIC_LEAD_IMPORT_SERVICE_URL=https://lead-import.presidential-digs.com
```

### Docker Compose Updates

Update the main CRM docker-compose.yml:

```yaml
services:
  # Remove lead-import-service from main compose file
  # Add external service reference
  frontend:
    environment:
      - NEXT_PUBLIC_LEAD_IMPORT_SERVICE_URL=http://lead-import-service:3000
    depends_on:
      - lead-import-service
      
  lead-import-service:
    external: true
    # This service is now managed separately
```

## 🧪 Testing Migration

### 1. Local Testing
```bash
# Test the new service locally
cd lead-import-service
npm install
npm run start:dev

# Test API endpoints
curl http://localhost:3000/health
curl http://localhost:3000/api
```

### 2. Integration Testing
```bash
# Test with main CRM frontend
# Update frontend to point to new service
# Test import/export functionality
# Verify all features work correctly
```

### 3. Staging Testing
```bash
# Deploy to staging environment
# Run full integration tests
# Test with staging data
# Verify performance and reliability
```

## 🚀 Deployment

### 1. Staging Deployment
```bash
# Push to staging branch
git push origin staging

# Monitor GitHub Actions
# Verify staging deployment
# Run smoke tests
```

### 2. Production Deployment
```bash
# Create release
git tag v1.0.0
git push origin v1.0.0

# Monitor deployment
# Verify production deployment
# Run health checks
```

## 📊 Monitoring and Verification

### 1. Health Checks
```bash
# Check service health
curl https://lead-import.presidential-digs.com/health

# Check metrics
curl https://lead-import.presidential-digs.com/metrics
```

### 2. Performance Monitoring
```bash
# Monitor response times
# Monitor error rates
# Monitor resource usage
# Monitor import/export success rates
```

### 3. Log Monitoring
```bash
# Check application logs
# Check error logs
# Check access logs
# Monitor for any issues
```

## 🔄 Rollback Plan

### If Issues Arise

1. **Immediate Rollback**
   ```bash
   # Revert to previous version
   kubectl rollout undo deployment/lead-import-service -n production
   ```

2. **Service Restoration**
   ```bash
   # If needed, restore service to main repository
   # Update frontend to use local service
   # Deploy from main repository
   ```

3. **Communication**
   ```bash
   # Notify stakeholders
   # Document issues
   # Plan fixes
   ```

## ✅ Post-Migration Checklist

### 1. Verification
- [ ] All API endpoints working
- [ ] Import/export functionality working
- [ ] Health checks passing
- [ ] Monitoring active
- [ ] Logs being collected

### 2. Documentation
- [ ] Update API documentation
- [ ] Update deployment guides
- [ ] Update troubleshooting guides
- [ ] Update monitoring guides

### 3. Team Communication
- [ ] Notify development team
- [ ] Update onboarding documentation
- [ ] Update development environment setup
- [ ] Schedule training if needed

## 🆘 Troubleshooting

### Common Issues

1. **Service Not Starting**
   ```bash
   # Check environment variables
   # Check MongoDB connection
   # Check Redis connection
   # Check logs for errors
   ```

2. **API Calls Failing**
   ```bash
   # Check CORS configuration
   # Check authentication
   # Check network connectivity
   # Check service health
   ```

3. **Import/Export Issues**
   ```bash
   # Check file upload configuration
   # Check database permissions
   # Check storage configuration
   # Check validation rules
   ```

### Support Contacts

- **Development Team**: dev@presidential-digs.com
- **DevOps Team**: devops@presidential-digs.com
- **Emergency Contact**: oncall@presidential-digs.com

## 📈 Benefits of Migration

### 1. Independent Deployment
- Deploy lead import service independently
- Faster iteration cycles
- Reduced deployment risk

### 2. Better Resource Management
- Dedicated resources for import service
- Better performance monitoring
- Scalable infrastructure

### 3. Improved Development
- Focused development team
- Clearer code ownership
- Better testing strategies

### 4. Enhanced Monitoring
- Service-specific monitoring
- Better error tracking
- Performance optimization

---

**Migration completed successfully! The Lead Import Service is now running as an independent microservice with its own CI/CD pipeline.**
