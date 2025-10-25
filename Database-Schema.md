# Database Schema

## Core Tables

### workflow_definitions
Stores workflow template definitions.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary Key |
| `name` | VARCHAR | Unique workflow name with version |
| `description` | TEXT | Workflow description |
| `version` | INTEGER | Version number |
| `status` | ENUM | DRAFT, ACTIVE, INACTIVE, ARCHIVED |
| `definition` | JSONB | Workflow definition JSON |
| `created_at` | TIMESTAMP | Creation timestamp |
| `updated_at` | TIMESTAMP | Last update timestamp |
| `created_by` | VARCHAR | Creator username |
| `updated_by` | VARCHAR | Last updater username |

### workflow_instances
Stores running workflow instances.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary Key |
| `workflow_definition_id` | UUID | Foreign Key to workflow_definitions |
| `name` | VARCHAR | Instance name |
| `status` | ENUM | RUNNING, COMPLETED, FAILED, SUSPENDED, CANCELLED |
| `current_step` | VARCHAR | Current executing step |
| `context` | JSONB | Instance context data |
| `started_at` | TIMESTAMP | Start timestamp |
| `completed_at` | TIMESTAMP | Completion timestamp |

### workflow_steps
Defines individual steps within a workflow.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary Key |
| `workflow_definition_id` | UUID | Foreign Key to workflow_definitions |
| `step_name` | VARCHAR | Step identifier |
| `step_type` | ENUM | HUMAN_TASK, AUTOMATED, GATEWAY, TIMER, SCRIPT, SERVICE_CALL |
| `step_order` | INTEGER | Execution order |
| `configuration` | JSONB | Step configuration |
| `next_steps` | JSONB | Next step mappings |
| `conditions` | JSONB | Conditional logic |

### workflow_executions
Tracks execution of individual steps.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary Key |
| `workflow_instance_id` | UUID | Foreign Key to workflow_instances |
| `step_name` | VARCHAR | Step being executed |
| `status` | ENUM | PENDING, RUNNING, COMPLETED, FAILED, SKIPPED, CANCELLED |
| `input_data` | JSONB | Input data for step |
| `output_data` | JSONB | Output data from step |
| `error_message` | TEXT | Error details if failed |
| `started_at` | TIMESTAMP | Execution start time |
| `completed_at` | TIMESTAMP | Execution completion time |

### workflow_assignments
Manages human task assignments.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary Key |
| `workflow_execution_id` | UUID | Foreign Key to workflow_executions |
| `assignee` | VARCHAR | Assigned user |
| `assigned_at` | TIMESTAMP | Assignment timestamp |
| `completed_at` | TIMESTAMP | Completion timestamp |
| `status` | ENUM | ASSIGNED, IN_PROGRESS, COMPLETED, REJECTED, DELEGATED |
| `comments` | TEXT | User comments |

## Sample Data

The system includes sample workflow definitions:

### Employee Onboarding (5 steps)
1. **HR Review** - Human task assigned to HR team
2. **IT Setup** - Automated task for system access
3. **Manager Approval** - Human task for manager sign-off
4. **Documentation** - Human task for paperwork completion
5. **Welcome Email** - Automated notification

### Purchase Approval (4 steps with conditions)
1. **Department Review** - Human task for initial review
2. **Budget Check** - Automated validation
3. **Manager Approval** - Conditional based on amount
4. **Finance Processing** - Final approval and payment

## Database Indexes

```sql
-- Performance indexes
CREATE INDEX idx_workflow_instances_status ON workflow_instances(status);
CREATE INDEX idx_workflow_executions_instance ON workflow_executions(workflow_instance_id);
CREATE INDEX idx_workflow_assignments_execution ON workflow_assignments(workflow_execution_id);
CREATE INDEX idx_workflow_definitions_status ON workflow_definitions(status);
CREATE INDEX idx_workflow_steps_definition ON workflow_steps(workflow_definition_id);
```

## Database Constraints

```sql
-- Foreign key constraints
ALTER TABLE workflow_instances 
ADD CONSTRAINT fk_instances_definition 
FOREIGN KEY (workflow_definition_id) REFERENCES workflow_definitions(id);

ALTER TABLE workflow_executions 
ADD CONSTRAINT fk_executions_instance 
FOREIGN KEY (workflow_instance_id) REFERENCES workflow_instances(id);

ALTER TABLE workflow_assignments 
ADD CONSTRAINT fk_assignments_execution 
FOREIGN KEY (workflow_execution_id) REFERENCES workflow_executions(id);

ALTER TABLE workflow_steps 
ADD CONSTRAINT fk_steps_definition 
FOREIGN KEY (workflow_definition_id) REFERENCES workflow_definitions(id);
```
