# Full-Stack Senior Developer Practice Exercise (1 Week)

## Overview
This exercise is designed to simulate a real-world project that a senior full-stack developer might encounter, covering C#, Angular, MS SQL, and Docker. The project should take approximately 35-40 hours to complete (1 week of full-time work).

## Project: Employee Performance Portal

### Business Requirements
Create a portal where managers can:
1. View employee lists with performance metrics
2. Assign and track quarterly performance goals
3. Provide feedback and ratings
4. Generate performance reports

Employees can:
1. View their performance metrics and goals
2. Submit self-assessments
3. View manager feedback

### Technical Requirements

#### Backend (C#/.NET Core)
1. Create a RESTful API with proper REST conventions
2. Implement:
   - Employee management (CRUD)
   - Performance goal tracking
   - Feedback system
   - Authentication/authorization
3. Use:
   - Entity Framework Core for data access
   - Repository pattern with Unit of Work
   - Dependency injection
   - JWT authentication
   - Logging
   - Input validation
   - Automated testing (xUnit/NUnit)

#### Database (MS SQL)
1. Design a normalized database schema with:
   - Employees table
   - Performance goals
   - Feedback records
   - Performance reviews
   - User accounts with roles
2. Implement:
   - Proper indexes
   - Foreign key relationships
   - Stored procedures for complex queries
   - Database seeding for initial data
3. Consider performance optimization techniques

#### Frontend (Angular)
1. Create a responsive SPA with:
   - Employee dashboard
   - Manager dashboard
   - Performance review forms
   - Goal tracking interface
   - Reporting views
2. Implement:
   - Angular modules and lazy loading
   - Reactive forms with validation
   - State management (NgRx preferred)
   - Authentication flow
   - Error handling
   - Unit testing (Jasmine/Karma)
   - E2E testing (Protractor or Cypress)
3. Use Angular Material or another UI component library

#### DevOps (Docker)
1. Containerize the application with:
   - Separate containers for frontend, backend, and database
   - Proper networking between containers
   - Environment configuration
2. Create docker-compose.yml for local development
3. Implement CI/CD considerations (describe in documentation)

### Deliverables
1. Complete source code with proper project structure
2. Database schema script and seeding data
3. Docker configuration files
4. Technical documentation including:
   - Architecture decisions
   - API documentation (Swagger preferred)
   - Setup instructions
   - Known limitations
5. Unit test coverage report
6. Brief user manual for the application

### Timeline Suggestions

**Day 1: Planning and Setup**
- Requirements analysis
- Database design
- Project skeleton setup
- Basic CI/CD pipeline

**Day 2: Backend Core**
- Implement base API structure
- Set up authentication
- Create core entities and repositories

**Day 3: Backend Completion**
- Finish all API endpoints
- Implement business logic
- Write unit tests

**Day 4: Frontend Core**
- Set up Angular project
- Implement authentication flow
- Create base services and state management

**Day 5: Frontend Completion**
- Build all UI components
- Connect to backend
- Implement responsive design

**Day 6: Integration and Docker**
- Containerize all components
- Set up inter-container communication
- Test full system integration

**Day 7: Polish and Documentation**
- Final testing
- Write documentation
- Prepare deliverables
- Performance optimizations

### Evaluation Criteria
1. Code quality and organization
2. Architecture decisions
3. Feature completeness
4. Error handling and validation
5. Testing coverage
6. Performance considerations
7. Security practices
8. Documentation quality
