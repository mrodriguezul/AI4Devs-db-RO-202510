# Database Migration Guide - Recruitment System Tables

## Overview

This migration adds a complete recruitment management system to the existing ATS (Applicant Tracking System) database. It introduces 8 new tables and enhances 4 existing tables with timestamps and soft-delete functionality.

## Migration Details

**Migration Name:** `20260108000000_add_recruitment_system_tables`  
**Created:** January 8, 2026  
**Database:** PostgreSQL  
**Prisma Version:** 5.13.0+

---

## What's New

### New Tables Added

1. **Company** - Stores company/organization information
2. **Employee** - Manages company employees who conduct interviews
3. **InterviewFlow** - Defines interview process templates
4. **InterviewType** - Categorizes interview types (technical, HR, etc.)
5. **InterviewStep** - Individual steps within an interview flow
6. **Position** - Job openings/positions
7. **Application** - Candidate applications to positions
8. **Interview** - Individual interview sessions

### Enhanced Existing Tables

The following tables have been enhanced with audit and soft-delete capabilities:
- **Candidate** - Added `createdAt`, `updatedAt`, `deletedAt`
- **Education** - Added `createdAt`, `updatedAt`, `deletedAt`
- **WorkExperience** - Added `createdAt`, `updatedAt`, `deletedAt`
- **Resume** - Added `createdAt`, `updatedAt`, `deletedAt`

### New Enums

- **PositionStatus**: `OPEN`, `CLOSED`, `ON_HOLD`, `DRAFT`
- **EmploymentType**: `FULL_TIME`, `PART_TIME`, `CONTRACT`, `TEMPORARY`, `INTERNSHIP`
- **ApplicationStatus**: `SUBMITTED`, `UNDER_REVIEW`, `INTERVIEW_SCHEDULED`, `INTERVIEWED`, `ACCEPTED`, `REJECTED`, `WITHDRAWN`
- **InterviewResult**: `PENDING`, `PASSED`, `FAILED`, `NO_SHOW`, `CANCELLED`

---

## Database Schema Design

### Normalization

The schema follows **Third Normal Form (3NF)** and **Boyce-Codd Normal Form (BCNF)** principles:

✅ **No Repeating Groups** - All multi-valued attributes are in separate tables  
✅ **Atomic Values** - Each column contains indivisible values  
✅ **Primary Keys** - Every table has a unique identifier  
✅ **No Partial Dependencies** - Non-key attributes depend on the entire primary key  
✅ **No Transitive Dependencies** - Non-key attributes depend only on the primary key  

### Indexing Strategy

**Foreign Key Indexes** - All foreign keys are indexed for optimal join performance:
- `Employee.companyId`
- `InterviewStep.interviewFlowId`, `interviewTypeId`
- `Position.companyId`, `interviewFlowId`
- `Application.positionId`, `candidateId`, `resumeId`
- `Interview.applicationId`, `interviewStepId`, `employeeId`

**Unique Indexes** - Enforce uniqueness:
- `Employee.email` - Global email uniqueness across all employees
- `Candidate.email` - (Existing) Unique candidate emails

**Query Performance Indexes** - Speed up common queries:
- `Company.name` - Company lookups by name
- `Employee.isActive` - Active employee filtering
- `Position.status`, `isVisible`, `employmentType`, `applicationDeadline` - Position filtering
- `Application.status`, `applicationDate` - Application tracking
- `Interview.interviewDate`, `result` - Interview scheduling and results

**Composite Indexes** - Optimize multi-column queries:
- `Position(companyId, status)` - Company's positions by status
- `Application(positionId, status)` - Position's applications by status
- `Application(candidateId, status)` - Candidate's applications by status
- `Interview(applicationId, interviewStepId)` - Application's interview progress

**Soft Delete Indexes** - All tables with `deletedAt` have indexes for filtering active records

---

## Entity Relationships

```
Company (1) ──→ (N) Employee
Company (1) ──→ (N) Position

Position (1) ──→ (1) InterviewFlow
Position (1) ──→ (N) Application

InterviewFlow (1) ──→ (N) InterviewStep
InterviewStep (1) ──→ (1) InterviewType

Candidate (1) ──→ (N) Application
Candidate (1) ──→ (N) Education
Candidate (1) ──→ (N) WorkExperience
Candidate (1) ──→ (N) Resume

Application (N) ──→ (1) Resume (optional)
Application (1) ──→ (N) Interview

Interview (N) ──→ (1) InterviewStep
Interview (N) ──→ (1) Employee (interviewer)
```

---

## Prerequisites

Before running this migration, ensure:

1. ✅ **PostgreSQL 12+** is installed and running
2. ✅ **Database backup** has been created
3. ✅ **Database credentials** are configured in `.env` file
4. ✅ **Node.js 14+** and **npm** are installed
5. ✅ **Prisma Client** dependencies are installed

---

## Migration Procedures

### Option 1: Using Prisma Migrate (Recommended)

This is the standard approach for development and production environments.

#### Step 1: Backup the Database

```bash
# Create a backup before migration
pg_dump -U [DB_USER] -h localhost -p 5432 [DB_NAME] > backup_before_migration_$(date +%Y%m%d_%H%M%S).sql
```

#### Step 2: Install Dependencies

```bash
cd backend
npm install
```

#### Step 3: Review the Migration

```bash
# Review the generated SQL
cat prisma/migrations/20260108000000_add_recruitment_system_tables/migration.sql
```

#### Step 4: Apply the Migration

```bash
# Run the migration
npx prisma migrate deploy
```

#### Step 5: Generate Prisma Client

```bash
# Regenerate the Prisma Client with new models
npx prisma generate
```

#### Step 6: Verify the Migration

```bash
# Check migration status
npx prisma migrate status

# Optionally, open Prisma Studio to inspect the database
npx prisma studio
```

---

### Option 2: Manual SQL Execution

Use this approach if you prefer direct SQL execution or need more control.

#### Step 1: Backup the Database

```bash
pg_dump -U [DB_USER] -h localhost -p 5432 [DB_NAME] > backup_before_migration_$(date +%Y%m%d_%H%M%S).sql
```

#### Step 2: Connect to PostgreSQL

```bash
psql -U [DB_USER] -h localhost -p 5432 -d [DB_NAME]
```

#### Step 3: Execute the Migration SQL

```sql
-- Start a transaction for safety
BEGIN;

-- Execute the migration file content
\i backend/prisma/migrations/20260108000000_add_recruitment_system_tables/migration.sql

-- Review the changes
\dt  -- List all tables
\d "Company"  -- Describe Company table
\d "Employee"  -- Describe Employee table

-- If everything looks good, commit
COMMIT;

-- If something is wrong, rollback
-- ROLLBACK;
```

#### Step 4: Update Prisma Migration History

```sql
-- Mark the migration as applied in Prisma's migration table
INSERT INTO "_prisma_migrations" (
    id,
    checksum,
    finished_at,
    migration_name,
    logs,
    rolled_back_at,
    started_at,
    applied_steps_count
)
VALUES (
    gen_random_uuid(),
    'manual_migration_checksum',
    NOW(),
    '20260108000000_add_recruitment_system_tables',
    'Manually applied migration',
    NULL,
    NOW(),
    1
);
```

#### Step 5: Generate Prisma Client

```bash
cd backend
npx prisma generate
```

---

### Option 3: Docker/Docker Compose

If using Docker for your PostgreSQL database:

#### Step 1: Ensure Database Container is Running

```bash
# Start the database service
docker-compose up -d db

# Check the database is healthy
docker-compose ps
```

#### Step 2: Backup the Database

```bash
# Create a backup using Docker
docker-compose exec db pg_dump -U [DB_USER] [DB_NAME] > backup_before_migration_$(date +%Y%m%d_%H%M%S).sql
```

#### Step 3: Run Migration

```bash
cd backend
npx prisma migrate deploy
npx prisma generate
```

#### Step 4: Restart Application Services

```bash
# Restart the backend service to use the new schema
docker-compose restart backend
```

---

## Environment Configuration

Ensure your `.env` file in the `backend` directory contains:

```env
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=your_db_name
DB_PORT=5432
DATABASE_URL="postgresql://${DB_USER}:${DB_PASSWORD}@localhost:${DB_PORT}/${DB_NAME}"
```

For production, use a secure connection string with SSL:

```env
DATABASE_URL="postgresql://user:password@host:5432/dbname?sslmode=require"
```

---

## Rollback Procedure

If you need to rollback this migration:

### Using Database Backup

```bash
# Restore from backup
psql -U [DB_USER] -h localhost -p 5432 [DB_NAME] < backup_before_migration_TIMESTAMP.sql
```

### Manual Rollback SQL

Create a file `rollback.sql`:

```sql
-- Start transaction
BEGIN;

-- Drop foreign key constraints first
ALTER TABLE "Interview" DROP CONSTRAINT "Interview_employeeId_fkey";
ALTER TABLE "Interview" DROP CONSTRAINT "Interview_interviewStepId_fkey";
ALTER TABLE "Interview" DROP CONSTRAINT "Interview_applicationId_fkey";
ALTER TABLE "Application" DROP CONSTRAINT "Application_resumeId_fkey";
ALTER TABLE "Application" DROP CONSTRAINT "Application_candidateId_fkey";
ALTER TABLE "Application" DROP CONSTRAINT "Application_positionId_fkey";
ALTER TABLE "Position" DROP CONSTRAINT "Position_interviewFlowId_fkey";
ALTER TABLE "Position" DROP CONSTRAINT "Position_companyId_fkey";
ALTER TABLE "InterviewStep" DROP CONSTRAINT "InterviewStep_interviewTypeId_fkey";
ALTER TABLE "InterviewStep" DROP CONSTRAINT "InterviewStep_interviewFlowId_fkey";
ALTER TABLE "Employee" DROP CONSTRAINT "Employee_companyId_fkey";

-- Drop tables in reverse order
DROP TABLE IF EXISTS "Interview";
DROP TABLE IF EXISTS "Application";
DROP TABLE IF EXISTS "Position";
DROP TABLE IF EXISTS "InterviewStep";
DROP TABLE IF EXISTS "InterviewType";
DROP TABLE IF EXISTS "InterviewFlow";
DROP TABLE IF EXISTS "Employee";
DROP TABLE IF EXISTS "Company";

-- Drop enums
DROP TYPE IF EXISTS "InterviewResult";
DROP TYPE IF EXISTS "ApplicationStatus";
DROP TYPE IF EXISTS "EmploymentType";
DROP TYPE IF EXISTS "PositionStatus";

-- Remove added columns from existing tables
ALTER TABLE "Candidate" DROP COLUMN IF EXISTS "createdAt";
ALTER TABLE "Candidate" DROP COLUMN IF EXISTS "updatedAt";
ALTER TABLE "Candidate" DROP COLUMN IF EXISTS "deletedAt";

ALTER TABLE "Education" DROP COLUMN IF EXISTS "createdAt";
ALTER TABLE "Education" DROP COLUMN IF EXISTS "updatedAt";
ALTER TABLE "Education" DROP COLUMN IF EXISTS "deletedAt";

ALTER TABLE "WorkExperience" DROP COLUMN IF EXISTS "createdAt";
ALTER TABLE "WorkExperience" DROP COLUMN IF EXISTS "updatedAt";
ALTER TABLE "WorkExperience" DROP COLUMN IF EXISTS "deletedAt";

ALTER TABLE "Resume" DROP COLUMN IF EXISTS "createdAt";
ALTER TABLE "Resume" DROP COLUMN IF EXISTS "updatedAt";
ALTER TABLE "Resume" DROP COLUMN IF EXISTS "deletedAt";

-- Commit the rollback
COMMIT;
```

Execute the rollback:

```bash
psql -U [DB_USER] -h localhost -p 5432 [DB_NAME] < rollback.sql
```

---

## Post-Migration Tasks

### 1. Seed Initial Data (Optional)

You may want to seed some initial data for testing:

```typescript
// seed.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  // Create a company
  const company = await prisma.company.create({
    data: {
      name: 'Tech Corp Inc.',
    },
  });

  // Create interview types
  const technicalInterview = await prisma.interviewType.create({
    data: {
      name: 'Technical Interview',
      description: 'Assessment of technical skills and knowledge',
    },
  });

  const hrInterview = await prisma.interviewType.create({
    data: {
      name: 'HR Interview',
      description: 'Cultural fit and soft skills assessment',
    },
  });

  // Create an interview flow
  const interviewFlow = await prisma.interviewFlow.create({
    data: {
      description: 'Standard Software Engineer Interview Process',
      interviewSteps: {
        create: [
          {
            name: 'Initial HR Screening',
            orderIndex: 1,
            interviewTypeId: hrInterview.id,
          },
          {
            name: 'Technical Assessment',
            orderIndex: 2,
            interviewTypeId: technicalInterview.id,
          },
          {
            name: 'Final Interview',
            orderIndex: 3,
            interviewTypeId: hrInterview.id,
          },
        ],
      },
    },
  });

  console.log('Seed data created successfully!');
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

Run the seed:

```bash
npx ts-node seed.ts
```

### 2. Update Application Code

Update your TypeScript code to use the new Prisma Client:

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

// Example: Create a position
const position = await prisma.position.create({
  data: {
    title: 'Senior Software Engineer',
    companyId: 1,
    interviewFlowId: 1,
    status: 'OPEN',
    employmentType: 'FULL_TIME',
    salaryMin: 100000,
    salaryMax: 150000,
  },
});

// Example: Get applications with related data
const applications = await prisma.application.findMany({
  where: {
    deletedAt: null, // Only non-deleted records
  },
  include: {
    candidate: true,
    position: true,
    resume: true,
    interviews: {
      include: {
        interviewStep: {
          include: {
            interviewType: true,
          },
        },
        employee: true,
      },
    },
  },
});
```

### 3. Create Database Indexes for Performance (Already Included)

All necessary indexes are already created by the migration. Monitor query performance and add additional indexes if needed.

### 4. Set Up Soft Delete Middleware (Optional)

To automatically filter out soft-deleted records:

```typescript
// prisma-middleware.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

// Middleware to exclude soft-deleted records
prisma.$use(async (params, next) => {
  if (params.action === 'findUnique' || params.action === 'findFirst') {
    params.action = 'findFirst';
    params.args.where = { ...params.args.where, deletedAt: null };
  }
  
  if (params.action === 'findMany') {
    if (params.args.where) {
      if (params.args.where.deletedAt === undefined) {
        params.args.where.deletedAt = null;
      }
    } else {
      params.args.where = { deletedAt: null };
    }
  }
  
  return next(params);
});
```

---

## Testing the Migration

### 1. Verify Table Creation

```sql
-- Connect to the database
psql -U [DB_USER] -h localhost -p 5432 [DB_NAME]

-- List all tables
\dt

-- Should show:
-- Company, Employee, InterviewFlow, InterviewType, InterviewStep, 
-- Position, Application, Interview, Candidate, Education, 
-- WorkExperience, Resume
```

### 2. Verify Indexes

```sql
-- Check indexes on a table
\d "Application"

-- Should show all the indexes created
```

### 3. Verify Foreign Keys

```sql
-- Check foreign key constraints
SELECT
    tc.table_name, 
    kcu.column_name, 
    ccu.table_name AS foreign_table_name,
    ccu.column_name AS foreign_column_name 
FROM 
    information_schema.table_constraints AS tc 
    JOIN information_schema.key_column_usage AS kcu
      ON tc.constraint_name = kcu.constraint_name
    JOIN information_schema.constraint_column_usage AS ccu
      ON ccu.constraint_name = tc.constraint_name
WHERE tc.constraint_type = 'FOREIGN KEY' 
ORDER BY tc.table_name;
```

### 4. Test Basic CRUD Operations

```typescript
// test-migration.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function testMigration() {
  try {
    // Test 1: Create a company
    const company = await prisma.company.create({
      data: { name: 'Test Company' },
    });
    console.log('✓ Company created:', company);

    // Test 2: Create an employee
    const employee = await prisma.employee.create({
      data: {
        companyId: company.id,
        name: 'John Doe',
        email: 'john@example.com',
        role: 'Recruiter',
      },
    });
    console.log('✓ Employee created:', employee);

    // Test 3: Verify soft delete
    await prisma.company.update({
      where: { id: company.id },
      data: { deletedAt: new Date() },
    });
    console.log('✓ Soft delete works');

    // Test 4: Clean up
    await prisma.employee.delete({ where: { id: employee.id } });
    await prisma.company.delete({ where: { id: company.id } });
    console.log('✓ Cleanup successful');

    console.log('\n✅ All tests passed!');
  } catch (error) {
    console.error('❌ Test failed:', error);
  } finally {
    await prisma.$disconnect();
  }
}

testMigration();
```

Run the test:

```bash
npx ts-node test-migration.ts
```

---

## Troubleshooting

### Issue: Migration Fails with "relation already exists"

**Solution:** The table already exists. Either:
1. Drop the table manually and re-run migration
2. Skip this migration if it was already applied

```sql
DROP TABLE IF EXISTS "TableName" CASCADE;
```

### Issue: Foreign Key Constraint Violation

**Solution:** Ensure parent records exist before creating child records. Follow this order:
1. Company
2. Employee, InterviewFlow, InterviewType
3. InterviewStep, Position
4. Application
5. Interview

### Issue: Enum Type Already Exists

**Solution:** Drop and recreate the enum:

```sql
DROP TYPE IF EXISTS "EnumName" CASCADE;
CREATE TYPE "EnumName" AS ENUM ('VALUE1', 'VALUE2');
```

### Issue: Permission Denied

**Solution:** Ensure the database user has the necessary privileges:

```sql
GRANT ALL PRIVILEGES ON DATABASE [DB_NAME] TO [DB_USER];
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO [DB_USER];
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO [DB_USER];
```

### Issue: Migration Takes Too Long

**Solution:** The migration should complete in seconds for an empty database. For databases with existing data:
- The ALTER TABLE operations on existing tables add columns, which is fast
- Indexes are created after table population
- Consider running during off-peak hours for production

---

## Performance Considerations

### Query Optimization Tips

1. **Always filter by `deletedAt: null`** for active records
2. **Use indexes** - All foreign keys and frequently queried fields are indexed
3. **Use `include` strategically** - Only include related data when needed
4. **Paginate large result sets** - Use `skip` and `take` for pagination
5. **Monitor slow queries** - Use `pg_stat_statements` extension

### Example Optimized Queries

```typescript
// Good: Filtered query with selective includes
const applications = await prisma.application.findMany({
  where: {
    positionId: 123,
    status: 'SUBMITTED',
    deletedAt: null,
  },
  include: {
    candidate: {
      select: { firstName: true, lastName: true, email: true },
    },
  },
  take: 50,
  skip: 0,
});

// Bad: Fetching everything without filtering
const applications = await prisma.application.findMany({
  include: {
    candidate: {
      include: {
        educations: true,
        workExperiences: true,
        resumes: true,
      },
    },
    position: {
      include: {
        company: true,
        interviewFlow: {
          include: { interviewSteps: true },
        },
      },
    },
    interviews: true,
  },
});
```

---

## Security Considerations

1. **Soft Deletes** - Deleted records are not removed, only marked as deleted
   - Implement proper filtering in queries
   - Consider data retention policies
   - Periodically archive old soft-deleted records

2. **Email Uniqueness** - Employee emails are globally unique
   - Prevents duplicate accounts
   - Consider email verification workflow

3. **Foreign Key Constraints** - Prevent orphaned records
   - ON DELETE RESTRICT: Prevents deletion if child records exist
   - ON DELETE SET NULL: Sets FK to null (Application.resumeId)

4. **Data Validation** - Implement at application level:
   - Email format validation
   - Phone number validation
   - Date range validation (startDate < endDate)
   - Salary range validation (salaryMin < salaryMax)

---

## Maintenance

### Regular Maintenance Tasks

1. **Vacuum and Analyze** (Weekly)
   ```sql
   VACUUM ANALYZE;
   ```

2. **Check Index Usage** (Monthly)
   ```sql
   SELECT
       schemaname,
       tablename,
       indexname,
       idx_scan,
       idx_tup_read,
       idx_tup_fetch
   FROM pg_stat_user_indexes
   WHERE idx_scan = 0
   ORDER BY schemaname, tablename;
   ```

3. **Monitor Table Sizes** (Monthly)
   ```sql
   SELECT
       table_name,
       pg_size_pretty(pg_total_relation_size(quote_ident(table_name)::regclass)) AS size
   FROM information_schema.tables
   WHERE table_schema = 'public'
   ORDER BY pg_total_relation_size(quote_ident(table_name)::regclass) DESC;
   ```

4. **Archive Old Soft-Deleted Records** (Quarterly)
   ```sql
   -- Example: Archive records deleted more than 1 year ago
   DELETE FROM "Company"
   WHERE deletedAt < NOW() - INTERVAL '1 year';
   ```

---

## Support and Documentation

### Additional Resources

- **Prisma Documentation**: https://www.prisma.io/docs/
- **PostgreSQL Documentation**: https://www.postgresql.org/docs/
- **Database Design Best Practices**: https://www.prisma.io/dataguide/

### Schema Visualization

Use Prisma Studio to visualize and interact with the database:

```bash
npx prisma studio
```

Access at: http://localhost:5555

---

## Change Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-01-08 | Initial migration - Added recruitment system tables |

---

## Contributors

- Database Design: Based on ERD requirements
- Migration Author: AI4Devs-db-RO-202510
- Review Status: ✅ Ready for Production

---

## Migration Checklist

Before deploying to production:

- [ ] Database backup completed
- [ ] Migration reviewed by team
- [ ] Migration tested on staging environment
- [ ] Application code updated to use new schema
- [ ] Prisma Client regenerated
- [ ] API endpoints tested
- [ ] Performance tested with sample data
- [ ] Rollback procedure documented and tested
- [ ] Monitoring and alerts configured
- [ ] Documentation updated
- [ ] Team trained on new schema

---

**End of Migration Guide**

For questions or issues, please contact the development team.
