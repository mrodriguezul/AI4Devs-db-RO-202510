# Database Schema Quick Reference

## Tables Summary

| Table | Purpose | Key Fields |
|-------|---------|-----------|
| **Company** | Organizations using the ATS | name |
| **Employee** | Company staff conducting interviews | name, email, role, isActive |
| **Position** | Job openings | title, status, employmentType, salary |
| **InterviewFlow** | Interview process templates | description |
| **InterviewType** | Types of interviews | name (Technical, HR, etc.) |
| **InterviewStep** | Steps in interview flows | name, orderIndex |
| **Candidate** | Job applicants | firstName, lastName, email |
| **Application** | Candidate applications | applicationDate, status |
| **Interview** | Interview sessions | interviewDate, result, score |
| **Education** | Candidate education | institution, title, dates |
| **WorkExperience** | Candidate work history | company, position, dates |
| **Resume** | Uploaded resumes | filePath, fileType |

## Enums

```typescript
enum PositionStatus {
  OPEN, CLOSED, ON_HOLD, DRAFT
}

enum EmploymentType {
  FULL_TIME, PART_TIME, CONTRACT, TEMPORARY, INTERNSHIP
}

enum ApplicationStatus {
  SUBMITTED, UNDER_REVIEW, INTERVIEW_SCHEDULED, 
  INTERVIEWED, ACCEPTED, REJECTED, WITHDRAWN
}

enum InterviewResult {
  PENDING, PASSED, FAILED, NO_SHOW, CANCELLED
}
```

## Common Queries

### Get all open positions for a company
```typescript
const positions = await prisma.position.findMany({
  where: {
    companyId: 1,
    status: 'OPEN',
    deletedAt: null,
  },
  include: {
    interviewFlow: {
      include: {
        interviewSteps: {
          include: { interviewType: true },
          orderBy: { orderIndex: 'asc' },
        },
      },
    },
  },
});
```

### Get candidate application history
```typescript
const candidate = await prisma.candidate.findUnique({
  where: { id: 1 },
  include: {
    applications: {
      where: { deletedAt: null },
      include: {
        position: {
          include: { company: true },
        },
        interviews: {
          include: {
            interviewStep: true,
            employee: true,
          },
          orderBy: { interviewDate: 'asc' },
        },
      },
    },
  },
});
```

### Get applications needing review
```typescript
const pendingApplications = await prisma.application.findMany({
  where: {
    status: 'SUBMITTED',
    deletedAt: null,
  },
  include: {
    candidate: true,
    position: true,
    resume: true,
  },
  orderBy: { applicationDate: 'asc' },
});
```

### Schedule an interview
```typescript
const interview = await prisma.interview.create({
  data: {
    applicationId: 123,
    interviewStepId: 1,
    employeeId: 456,
    interviewDate: new Date('2026-01-15T10:00:00'),
    result: 'PENDING',
  },
});

// Update application status
await prisma.application.update({
  where: { id: 123 },
  data: { status: 'INTERVIEW_SCHEDULED' },
});
```

### Soft delete a record
```typescript
await prisma.position.update({
  where: { id: 1 },
  data: { deletedAt: new Date() },
});
```

### Get interview statistics
```typescript
const stats = await prisma.interview.groupBy({
  by: ['result'],
  where: {
    deletedAt: null,
    interviewDate: {
      gte: new Date('2026-01-01'),
    },
  },
  _count: {
    id: true,
  },
});
```

## Index Usage

All tables have optimized indexes for:
- Foreign key lookups
- Status filtering
- Date range queries
- Soft delete filtering
- Common composite queries

Run `EXPLAIN ANALYZE` on your queries to verify index usage.

## Best Practices

1. ✅ Always filter `deletedAt: null` for active records
2. ✅ Use `select` to limit returned fields
3. ✅ Use `include` judiciously (only needed relations)
4. ✅ Implement pagination with `skip` and `take`
5. ✅ Validate data at application level
6. ✅ Use transactions for multi-step operations
7. ✅ Monitor query performance regularly

## Migration File Location

- **Schema**: `backend/prisma/schema.prisma`
- **Migration SQL**: `backend/prisma/migrations/20260108000000_add_recruitment_system_tables/migration.sql`
- **Full Guide**: `backend/prisma/migrations/DATABASE_MIGRATION_README.md`
