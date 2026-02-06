# v3 Migration Plan for Eyimu System

## Executive Summary

This document outlines the sunset strategy for the **eyimu** back-office system as it gets replaced by **OneBackend v3** (one_platform_v3). This is a living document that tracks the migration progress and provides guidance for the transition.

## Current System: Eyimu

### Overview
- **Name**: eyimu_dhms_manage (Dairy Herd Management System)
- **Company**: YimuCloud (一牧云)
- **Purpose**: Administrative back-office for dairy farm management
- **Technology Stack**:
  - Spring MVC 4.1.4
  - Hibernate 4.3.8
  - PostgreSQL
  - JSP with JSTL
  - WAR deployment

### Architecture

```
Web Layer (JSP + Spring MVC)
    ↓
Service Layer (Spring Beans)
    ↓
DAO Layer (Hibernate/JPA)
    ↓
PostgreSQL Database
```

### Core Modules

1. **Login Module** - Session-based authentication
2. **Customer Management** - Group (Company) and Farm management
3. **DWeb Maintenance** - Data synchronization, imports, KPIs
4. **System Settings** - Users, roles, menus, data dictionary

### Database Schema

Key tables:
- `t_farm_info` - Farm/pasture data
- `t_group_info` - Company/group data  
- `t_user_info` - System users
- `t_emp_info` - Employee records
- `t_pen_info` - Barn/pen data
- `t_cow_info` - Cattle records
- `t_role_info` - System roles
- `t_menu_info` - Menu configuration
- `t_data_info` - Data dictionary

## Target System: OneBackend v3

### Overview
- **Name**: OneBackend v3 (one_platform_v3)
- **Technology**: Phoenix LiveView + Elixir
- **Database**: PostgreSQL with Aurora RDS sharding
- **Architecture**: Modern reactive web, API-first

### Key Differences

| Aspect | Eyimu | v3 |
|--------|-------|-----|
| Frontend | Server-rendered JSP | Phoenix LiveView (reactive) |
| API Style | MVC endpoints | RESTful API with OpenAPI |
| Auth | Session-based | Token-based (JWT) |
| Database | Single PostgreSQL | Sharded Aurora RDS |
| Multi-tenant | Manual | Built-in pod topology |
| Mobile API | Separate/legacy | Unified with web |

## Migration Timeline

### Phase 1: API Foundation (Q1 2026)
**Status**: v3 Building
**Eyimu Action**: Maintenance mode, bug fixes only

v3 will build:
- User management APIs
- Company/Group management
- Facility administration
- Basic authentication

**No changes to eyimu during this phase.**

### Phase 2: Feature Development (Q1-Q2 2026)
**Status**: v3 Building, Eyimu Feature Freeze
**Eyimu Action**: 
- Stop all new feature development
- Only critical bug fixes
- Begin documentation of business logic

v3 will build:
- Admin dashboard
- Data import pipeline
- Herd synchronization
- KPI calculation engine

### Phase 3: Dual-Write Testing (Q2 2026)
**Status**: Parallel Operation
**Eyimu Action**:
- Export all historical data
- Create data validation scripts
- Support testing team

Both systems run in parallel:
- All writes go to both eyimu and v3
- v3 validates data consistency
- Users gradually migrate to v3

### Phase 4: Migration (Q3 2026)
**Status**: Data Migration
**Eyimu Action**:
- Final data export
- Read-only mode
- Support cutover

Steps:
1. Eyimu goes read-only
2. Final data sync to v3
3. DNS/load balancer switch to v3
4. Eyimu kept for emergency rollback

### Phase 5: Deprecation (Q4 2026)
**Status**: Eyimu Shutdown
**Eyimu Action**:
- Archive codebase
- Document final state
- Retain backups for 1 year

## Data Migration Strategy

### What Data Must Migrate

**Critical (Must Have)**:
- All companies/groups
- All farms/pastures  
- All users and permissions
- All cattle records
- Current herd assignments
- Active employees

**Important (Should Have)**:
- Historical breeding records
- Historical health events
- Historical milk production
- Equipment configurations
- Pen/location mappings

**Optional (Nice to Have)**:
- Audit logs older than 2 years
- Deleted records for compliance
- System configuration history

### Migration Approach

```
Step 1: Schema Mapping
    Eyimu Table → v3 Schema
    
Step 2: Data Export
    PostgreSQL dump → JSON/CSV
    
Step 3: Transformation
    Map fields, validate data
    
Step 4: Import to v3
    Via v3 admin APIs or direct DB
    
Step 5: Validation
    Counts match, spot checks
```

### Export Scripts Needed

Create in `docs/migration/scripts/`:

1. `export_companies.sql` - Groups/companies
2. `export_farms.sql` - Farm data  
3. `export_users.sql` - User accounts
4. `export_cows.sql` - Cattle records
5. `export_history.sql` - Historical events
6. `export_permissions.sql` - Role mappings

## API Compatibility

### No Direct API Compatibility

**Important**: v3 does NOT provide API compatibility with eyimu endpoints.

Eyimu endpoints like:
- `/farmInfo/qryFarmList`
- `/userInfo/qryUserList`
- `/updHerd/submitUpd`

Will be replaced with v3 RESTful equivalents:
- `GET /api/v3/facilities`
- `GET /api/v3/users`
- `POST /api/v3/admin/sync/herd`

### Client Migration Required

Any clients using eyimu endpoints must update to v3 APIs:
- Web admin users → v3 web interface
- Mobile apps → OneMobile using v3 APIs
- Integrations → New v3 API contracts

## Feature Mapping

### Critical Features (Must Migrate)

| Eyimu Feature | v3 Equivalent | Priority |
|---------------|---------------|----------|
| Farm CRUD | Facilities API | HIGH |
| User Management | Users API | HIGH |
| Company Management | Companies API | HIGH |
| Herd Sync | Sync workflow | HIGH |
| Data Import | Import pipeline | HIGH |
| Role Management | Roles API | HIGH |
| Equipment Mgmt | Equipment API | MEDIUM |
| NAAB Bulls | Integration API | LOW |

### Eyimu-Specific Features (Evaluate)

Some eyimu features may not migrate 1:1:

1. **Menu Management** - v3 uses Phoenix LiveView routing
2. **Data Dictionary** - May become code tables in v3
3. **SQL Query Builder** - May be replaced with predefined reports
4. **Version Management** - May be deprecated

## Code Preservation

### What to Archive

After migration, preserve:

1. **Full Git Repository** - For historical reference
2. **Database Schema** - Entity relationship diagrams
3. **Business Logic Documentation** - Key algorithms
4. **Export Scripts** - For future data needs
5. **Final Database Dump** - For compliance

### Archive Location

```
Archive Structure:
/docs/migration/archive/
├── codebase/              # Final eyimu code
├── database/
│   ├── schema/             # SQL DDL
│   ├── final_dump/         # PostgreSQL dump
│   └── er_diagrams/        # Schema diagrams
├── documentation/
│   ├── business_logic/     # Algorithm docs
│   └── api_reference/      # Endpoint inventory
└── scripts/
    ├── export/             # Data export tools
    └── validation/         # Data validation
```

## Risk Mitigation

### Rollback Plan

If migration fails:
1. DNS switch back to eyimu
2. Eyimu kept in warm standby during migration
3. Database kept with final sync point
4. Can rollback within 24 hours

### Data Safety

- Multiple backup copies before migration
- Data validation at each step
- Spot-check comparison tools
- Audit trail of all migrations

## Team Responsibilities

### Eyimu Team (Until Deprecation)

1. **Support**: Help v3 team understand business logic
2. **Documentation**: Document algorithms and workflows
3. **Data Export**: Create and run export scripts
4. **Testing**: Validate migrated data accuracy
5. **Maintenance**: Bug fixes only, no new features

### Handoff Checklist

- [ ] All business logic documented
- [ ] All database relationships mapped
- [ ] All export scripts tested
- [ ] All critical bugs fixed
- [ ] Team knowledge transfer completed
- [ ] Go/no-go decision made

## Communication Plan

### Stakeholders

1. **Current Users** - Admins using eyimu daily
2. **Farm Managers** - End customers
3. **IT Support** - Help desk team
4. **Development** - v3 and mobile teams
5. **Management** - Project sponsors

### Timeline Communication

- **T-3 months**: Announce migration timeline
- **T-2 months**: Feature freeze announced
- **T-1 month**: Training on v3 begins
- **T-2 weeks**: Final data export
- **T-1 week**: Read-only mode
- **T-Day**: Cutover to v3

## Success Metrics

1. **Zero data loss** - All records migrated accurately
2. **User adoption** - 100% of users on v3 within 30 days
3. **Feature parity** - All critical features working
4. **Performance** - v3 equal or better than eyimu
5. **API stability** - OneMobile fully migrated to v3 APIs

## Open Questions

1. How long to keep eyimu in read-only mode?
2. Which historical data is truly required?
3. How to handle eyimu-specific customizations?
4. What's the rollback trigger criteria?
5. How to migrate active user sessions?

## Next Steps

1. **Finalize export scripts** - For all critical tables
2. **Create validation tools** - Compare eyimu vs v3 data
3. **Document business logic** - Algorithms and rules
4. **Plan user training** - v3 interface walkthrough
5. **Set exact cutover date** - Based on v3 readiness

---

**Document Owner**: Eyimu Migration Team  
**Last Updated**: 2026-02-06  
**Status**: Active Planning  
**Next Review**: Weekly until cutover
