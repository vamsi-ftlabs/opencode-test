# Product Requirements Document: Onboarding Steps API

## Document Information
- **Version**: 1.0
- **Date**: 2024-12-19
- **Status**: Draft
- **Author**: Development Team
- **Last Updated**: 2024-12-19

## 1. Executive Summary

This PRD outlines the requirements for creating a new API endpoint that returns the onboarding steps configuration for the Klynk platform. This endpoint will enable dynamic onboarding flow management without requiring client-side application updates.

## 2. Problem Statement

### Current State
- Onboarding steps are hardcoded in client applications (mobile, web)
- Any changes to the onboarding flow require deploying new client versions
- Inconsistent onboarding experiences across platforms
- Difficult to A/B test different onboarding flows
- No centralized source of truth for onboarding step configuration

### Pain Points
- **Development Overhead**: Changes require coordination across multiple client teams
- **Deployment Delays**: Client app store review processes delay onboarding improvements
- **Maintenance Burden**: Multiple codebases need updates for the same change
- **User Experience**: Cannot quickly iterate on onboarding based on user feedback

## 3. Goals and Objectives

### Primary Goals
1. **Centralize Configuration**: Store onboarding steps in a single, easily modifiable location
2. **Enable Dynamic Updates**: Allow onboarding flow changes without client deployments
3. **Improve Maintainability**: Reduce code duplication across client applications
4. **Support A/B Testing**: Enable experimentation with different onboarding flows

### Success Metrics
- Reduction in time to update onboarding flow (target: < 1 day vs. current 1-2 weeks)
- Ability to update onboarding steps without client deployments
- Consistent onboarding experience across all platforms
- Zero client-side code changes required for onboarding step updates

## 4. User Stories

### As a Product Manager
- I want to update onboarding steps quickly based on user feedback
- I want to A/B test different onboarding flows
- I want to ensure all platforms show the same onboarding steps

### As a Developer
- I want onboarding steps in a single, version-controlled location
- I want to update steps without touching client code
- I want clear API documentation for integration

### As a Client Application
- I want to fetch onboarding steps dynamically
- I want to handle step updates gracefully
- I want to cache steps for offline support

## 5. Requirements

### 5.1 Functional Requirements

#### FR1: API Endpoint
- **Requirement**: Create GET endpoint at `/user/onboarding/steps`
- **Priority**: P0 (Critical)
- **Description**: Endpoint must return the complete onboarding steps configuration
- **Acceptance Criteria**:
  - Endpoint returns 200 status code on success
  - Response follows standard API response format
  - Response includes all required step fields

#### FR2: Response Structure
- **Requirement**: Response must include array of step objects with specific fields
- **Priority**: P0 (Critical)
- **Fields Required**:
  - `routeName` (string): Unique identifier for the step route
  - `name` (string): Display name/title for the step
  - `description` (string): Optional description text
  - `required` (boolean): Whether step is mandatory
  - `question` (number): Order/sequence number in the flow
- **Acceptance Criteria**:
  - All fields are present in response
  - Data types match specification
  - Steps are ordered by `question` number

#### FR3: Constants Storage
- **Requirement**: Steps configuration stored in dedicated constants file
- **Priority**: P0 (Critical)
- **Location**: `src/features/user/constants/onboarding-steps.constant.ts` (or similar)
- **Acceptance Criteria**:
  - File follows project naming conventions
  - Constants are exported and easily modifiable
  - File is version-controlled

#### FR4: Authentication
- **Requirement**: Determine authentication requirements
- **Priority**: P1 (High)
- **Options**:
  - Option A: Public endpoint (no auth required) - supports initial onboarding
  - Option B: Optional auth (works with or without token)
  - Option C: Required auth (FirebaseAuthGuard)
- **Recommendation**: Option B (Optional auth) - allows flexibility
- **Acceptance Criteria**: 
  - Endpoint accessible during initial onboarding flow
  - Security considerations addressed

#### FR5: Error Handling
- **Requirement**: Proper error responses for failure scenarios
- **Priority**: P1 (High)
- **Scenarios**:
  - Server errors (500)
  - Invalid requests (400)
- **Acceptance Criteria**:
  - Error responses follow standard format
  - Appropriate HTTP status codes
  - Meaningful error messages

### 5.2 Non-Functional Requirements

#### NFR1: Performance
- **Requirement**: Response time < 200ms (p95)
- **Priority**: P1 (High)
- **Rationale**: Called during onboarding flow, should be fast

#### NFR2: Availability
- **Requirement**: 99.9% uptime
- **Priority**: P1 (High)
- **Rationale**: Critical for new user onboarding

#### NFR3: Caching
- **Requirement**: Support client-side caching
- **Priority**: P2 (Medium)
- **Implementation**: Include cache headers (ETag, Cache-Control)
- **Rationale**: Steps rarely change, can be cached aggressively

#### NFR4: Documentation
- **Requirement**: Complete Swagger/OpenAPI documentation
- **Priority**: P1 (High)
- **Includes**:
  - Endpoint description
  - Request/response schemas
  - Example responses
  - Error scenarios

#### NFR5: Backward Compatibility
- **Requirement**: Maintain compatibility with existing onboarding flow
- **Priority**: P0 (Critical)
- **Rationale**: Must not break existing client implementations

### 5.3 Technical Requirements

#### TR1: Code Standards
- Follow NestJS best practices
- Use DTOs for request/response validation
- Follow project naming conventions (kebab-case for files)
- Include JSDoc comments

#### TR2: Testing
- Unit tests for service method
- Integration tests for API endpoint
- Test coverage > 80%

#### TR3: Type Safety
- TypeScript strict mode
- Proper interfaces/types for all data structures
- No `any` types

## 6. API Specification

### 6.1 Endpoint Details

**Endpoint**: `GET /user/onboarding/steps`

**Authentication**: [TO BE DETERMINED - See Questions Section]

**Request Headers**:
```
Authorization: Bearer <token> (optional)
Content-Type: application/json
```

**Request Parameters**: None

**Query Parameters**: None

### 6.2 Response Schema

#### Success Response (200 OK)

```typescript
{
  statusCode: 200,
  message: "Onboarding steps fetched successfully",
  data: OnboardingStep[]
}

interface OnboardingStep {
  routeName: string;      // e.g., 'name', 'photo', 'metrics'
  name: string;           // Display name/title
  description: string;    // Optional description
  required: boolean;      // Whether step is mandatory
  question: number;       // Order/sequence number
}
```

#### Example Response

```json
{
  "statusCode": 200,
  "message": "Onboarding steps fetched successfully",
  "data": [
    {
      "routeName": "name",
      "name": "Get ready to dig in! What can we call you?",
      "description": "",
      "required": true,
      "question": 1
    },
    {
      "routeName": "photo",
      "name": "Which foodie avatar speaks to you?",
      "description": "",
      "required": true,
      "question": 2
    },
    {
      "routeName": "metrics",
      "name": "Unlock tailored dishes based on your stats!",
      "description": "",
      "required": false,
      "question": 3
    },
    {
      "routeName": "livingScenario",
      "name": "Let's get a glimpse into your living adventure",
      "description": "",
      "required": false,
      "question": 4
    },
    {
      "routeName": "dietaryPreference",
      "name": "What is your Dietary Preference?",
      "description": "",
      "required": true,
      "question": 5
    },
    {
      "routeName": "allergiesData",
      "name": "Do you have any Food Allergies?",
      "description": "",
      "required": false,
      "question": 6
    }
  ]
}
```

#### Error Responses

**400 Bad Request**
```json
{
  "statusCode": 400,
  "message": "Invalid request",
  "error": "Bad Request"
}
```

**500 Internal Server Error**
```json
{
  "statusCode": 500,
  "message": "Internal server error",
  "error": "Internal Server Error"
}
```

### 6.3 Response Headers

```
Cache-Control: public, max-age=3600
ETag: "version-hash"
Content-Type: application/json
```

## 7. Implementation Details

### 7.1 File Structure

```
src/features/user/
├── constants/
│   └── onboarding-steps.constant.ts  (NEW)
├── dto/
│   └── onboarding-steps.dto.ts       (NEW)
├── user.controller.ts                 (MODIFY - add endpoint)
└── user.service.ts                    (MODIFY - add method)
```

### 7.2 Constants File

**File**: `src/features/user/constants/onboarding-steps.constant.ts`

```typescript
export interface OnboardingStep {
  routeName: string;
  name: string;
  description: string;
  required: boolean;
  question: number;
}

export const ONBOARDING_STEPS: OnboardingStep[] = [
  {
    routeName: 'name',
    name: "Get ready to dig in! What can we call you?",
    description: '',
    required: true,
    question: 1,
  },
  {
    routeName: 'photo',
    name: 'Which foodie avatar speaks to you?',
    description: '',
    required: true,
    question: 2,
  },
  {
    routeName: 'metrics',
    name: 'Unlock tailored dishes based on your stats!',
    description: '',
    required: false,
    question: 3,
  },
  {
    routeName: 'livingScenario',
    name: 'Let's get a glimpse into your living adventure',
    description: '',
    required: false,
    question: 4,
  },
  {
    routeName: 'dietaryPreference',
    name: 'What is your Dietary Preference?',
    description: '',
    required: true,
    question: 5,
  },
  {
    routeName: 'allergiesData',
    name: "Do you have any Food Allergies?",
    description: '',
    required: false,
    question: 6,
  },
];
```

### 7.3 DTO Structure

**File**: `src/features/user/dto/onboarding-steps.dto.ts`

```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsString, IsBoolean, IsNumber, IsNotEmpty } from 'class-validator';

export class OnboardingStepDto {
  @IsString()
  @IsNotEmpty()
  @ApiProperty({
    description: 'Route identifier for the onboarding step',
    example: 'name',
  })
  routeName: string;

  @IsString()
  @IsNotEmpty()
  @ApiProperty({
    description: 'Display name/title for the step',
    example: "Get ready to dig in! What can we call you?",
  })
  name: string;

  @IsString()
  @ApiProperty({
    description: 'Optional description text for the step',
    example: '',
    required: false,
  })
  description: string;

  @IsBoolean()
  @IsNotEmpty()
  @ApiProperty({
    description: 'Whether the step is mandatory',
    example: true,
  })
  required: boolean;

  @IsNumber()
  @IsNotEmpty()
  @ApiProperty({
    description: 'Order/sequence number in the onboarding flow',
    example: 1,
  })
  question: number;
}

export class OnboardingStepsResponseDto {
  @IsNumber()
  @IsNotEmpty()
  @ApiProperty({
    description: 'HTTP Status code',
    example: 200,
  })
  statusCode: number;

  @IsString()
  @IsNotEmpty()
  @ApiProperty({
    description: 'Response message',
    example: 'Onboarding steps fetched successfully',
  })
  message: string;

  @ApiProperty({
    description: 'Array of onboarding steps',
    type: [OnboardingStepDto],
  })
  data: OnboardingStepDto[];
}
```

### 7.4 Controller Implementation

Add to `user.controller.ts`:

```typescript
@Get('/onboarding/steps')
@ApiOperation({
  summary: 'Get onboarding steps configuration',
  description: 'Returns the configuration for all onboarding steps. This endpoint provides the step order, names, descriptions, and requirements that clients should follow during the onboarding process.',
})
@ApiCommonResponses({
  type: OnboardingStepsResponseDto,
})
async getOnboardingSteps(): Promise<OnboardingStepsResponseDto> {
  return await this.userService.getOnboardingSteps();
}
```

### 7.5 Service Implementation

Add to `user.service.ts`:

```typescript
async getOnboardingSteps(): Promise<OnboardingStepsResponseDto> {
  try {
    return {
      statusCode: HttpStatus.OK,
      message: 'Onboarding steps fetched successfully',
      data: ONBOARDING_STEPS,
    };
  } catch (error) {
    this.logger.error('Error fetching onboarding steps', error);
    throw new InternalServerErrorException(
      'Failed to fetch onboarding steps',
    );
  }
}
```

## 8. Testing Strategy

### 8.1 Unit Tests

**Test Cases**:
1. Service method returns correct step data
2. Steps are in correct order (sorted by question number)
3. All required fields are present
4. Error handling works correctly

### 8.2 Integration Tests

**Test Cases**:
1. GET endpoint returns 200 with valid response
2. Response structure matches DTO
3. Response includes all expected steps
4. Error responses are properly formatted

### 8.3 Manual Testing

**Test Scenarios**:
1. Call endpoint and verify response
2. Verify steps are in correct order
3. Test with and without authentication (if optional)
4. Verify caching headers are present

## 9. Deployment Plan

### 9.1 Pre-Deployment Checklist
- [ ] Code review completed
- [ ] Unit tests passing
- [ ] Integration tests passing
- [ ] Swagger documentation updated
- [ ] Constants file reviewed and approved
- [ ] Security review (if auth required)

### 9.2 Deployment Steps
1. Merge feature branch to development
2. Deploy to staging environment
3. Verify endpoint in staging
4. Update client applications to use new endpoint (if needed)
5. Deploy to production
6. Monitor for errors

### 9.3 Rollback Plan
- Revert to previous version if critical issues found
- Client applications should handle missing/empty responses gracefully

## 10. Open Questions

### Q1: Authentication Requirements
**Question**: Should this endpoint require authentication?
- **Option A**: Public (no auth) - Simplest, supports initial onboarding
- **Option B**: Optional auth - Works with or without token
- **Option C**: Required auth - More secure, but may complicate initial onboarding

**Recommendation**: Option B (Optional auth) - provides flexibility while maintaining security for authenticated requests.

**Decision Needed**: [ ] Option A [ ] Option B [ ] Option C

### Q2: Caching Strategy
**Question**: How aggressively should we cache the response?
- **Option A**: No caching (always fresh)
- **Option B**: Short cache (5-15 minutes)
- **Option C**: Long cache (1 hour+)

**Recommendation**: Option C (1 hour) - Steps rarely change, can cache aggressively.

**Decision Needed**: [ ] Option A [ ] Option B [ ] Option C

### Q3: Versioning
**Question**: Should we support versioning of onboarding steps?
- **Option A**: Single version (current approach)
- **Option B**: Version parameter in request
- **Option C**: Version in response for client compatibility checks

**Recommendation**: Option A for now, but design allows for future versioning.

**Decision Needed**: [ ] Option A [ ] Option B [ ] Option C

### Q4: Platform-Specific Steps
**Question**: Should steps differ by platform (mobile vs web)?
- **Option A**: Same steps for all platforms
- **Option B**: Platform-specific steps (via query parameter or header)

**Recommendation**: Option A for MVP, Option B can be added later if needed.

**Decision Needed**: [ ] Option A [ ] Option B

### Q5: Localization
**Question**: Should we support multiple languages?
- **Option A**: English only (current)
- **Option B**: Multi-language support (via Accept-Language header)

**Recommendation**: Option A for MVP, Option B for future enhancement.

**Decision Needed**: [ ] Option A [ ] Option B

### Q6: Step Validation
**Question**: Should we validate step completeness or dependencies?
- **Option A**: Return all steps, no validation
- **Option B**: Validate step order, required fields, etc.

**Recommendation**: Option A for MVP - validation can be added later.

**Decision Needed**: [ ] Option A [ ] Option B

## 11. Future Enhancements

### Phase 2 Features
1. **Platform-Specific Steps**: Different steps for mobile vs web
2. **A/B Testing Support**: Multiple step configurations
3. **Localization**: Multi-language support
4. **Step Dependencies**: Conditional step visibility
5. **Analytics**: Track which steps users complete
6. **Dynamic Step Ordering**: Based on user responses

### Phase 3 Features
1. **Admin UI**: Visual editor for onboarding steps
2. **Step Templates**: Reusable step configurations
3. **Versioning**: Support multiple step versions
4. **Rollout Control**: Gradual rollout of new steps

## 12. Risks and Mitigations

### Risk 1: Breaking Changes
- **Risk**: Changing steps breaks existing client implementations
- **Mitigation**: Maintain backward compatibility, version API if needed
- **Impact**: Medium

### Risk 2: Performance Issues
- **Risk**: Endpoint becomes slow under load
- **Mitigation**: Implement caching, optimize response
- **Impact**: Low (static data, should be fast)

### Risk 3: Client Caching
- **Risk**: Clients cache old steps and don't see updates
- **Mitigation**: Proper cache headers, client-side cache invalidation
- **Impact**: Medium

### Risk 4: Security Concerns
- **Risk**: Public endpoint exposes internal structure
- **Mitigation**: Review security implications, add auth if needed
- **Impact**: Low (steps are not sensitive data)

## 13. Dependencies

### Internal Dependencies
- User module structure
- Existing onboarding DTOs
- API response patterns

### External Dependencies
- None

### Client Dependencies
- Client applications need to integrate new endpoint
- May require client-side updates to use dynamic steps

## 14. Timeline

### Estimated Effort
- **Development**: 4-6 hours
- **Testing**: 2-3 hours
- **Documentation**: 1-2 hours
- **Code Review**: 1 hour
- **Total**: 8-12 hours (1-1.5 days)

### Milestones
1. **Day 1**: Implementation and unit tests
2. **Day 2**: Integration tests, documentation, code review
3. **Day 3**: Deployment and verification

## 15. Success Criteria

### Definition of Done
- [ ] Endpoint implemented and tested
- [ ] Constants file created with initial steps
- [ ] Swagger documentation complete
- [ ] Unit and integration tests passing
- [ ] Code reviewed and approved
- [ ] Deployed to staging
- [ ] Verified in staging environment
- [ ] PRD questions answered and decisions documented

### Acceptance Criteria
- [ ] GET `/user/onboarding/steps` returns 200 with correct structure
- [ ] Response includes all 6 steps in correct order
- [ ] Constants file is easily modifiable
- [ ] Documentation is complete
- [ ] No breaking changes to existing functionality

## 16. References

### Related Documents
- [Onboarding Flow Documentation](./onboarding-flow.md)
- [User Module API Documentation](../../../README.md)
- [Project Coding Standards](../../../../.cursor/rules/klynk-backend-cursor-rules.mdc)

### Related APIs
- `GET /user/onboarding/requirements` - Returns dynamic onboarding data (diet preferences, allergies, etc.)
- `POST /user/onboarding/:platform` - Completes onboarding process

### Related Issues
- GitHub Issue: [Link to issue when created]

---

## Document Approval

- **Product Manager**: _________________ Date: _______
- **Tech Lead**: _________________ Date: _______
- **Backend Lead**: _________________ Date: _______

---

**Next Steps**:
1. Review and answer open questions (Section 10)
2. Get stakeholder approval
3. Begin implementation
4. Update this document with decisions and final specifications
