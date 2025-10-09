# Spiceworks Ticket Export Documentation

## Overview
This document describes the structure and contents of the Spiceworks help desk system export file. The export contains all data from the help desk system including users, tickets, organizations, categories, and custom attributes.

## File Information
- **Format**: JSON
- **Size**: Large (can be several hundred MB for active systems)
- **Encoding**: UTF-8
- **Schema Validation**: Use the provided `spiceworks_schema.json` for validation

## Data Structure

### Root Object
The JSON file contains five main arrays at the root level:
- `users`: All user accounts (admins and end users)
- `tickets`: All support tickets with full history
- `organizations`: Departments/organizations
- `categories`: Ticket categories
- `custom_attributes`: Custom field definitions

### Key Relationships
- **Users ↔ Tickets**: `created_by`, `assigned_to`, `end_user_id` fields reference `users.import_id`
- **Tickets ↔ Organizations**: `organization_id` references `organizations.import_id`
- **Tickets ↔ Comments**: Comments are nested under `tickets[].Comments[]`
- **Custom Attributes**: `tickets[].CustomAttributes[].custom_attribute_id` references `custom_attributes[].import_id`

## Data Models

### Users
- **Purpose**: Contains all user accounts in the system
- **Key Fields**:
  - `email`: Primary identifier (unique)
  - `role`: "admin" or "end_user"
  - `import_id`: Internal system ID
- **Notes**: Some end users may have null `first_name`/`last_name` fields

### Tickets
- **Purpose**: Main entity containing all support requests
- **Key Fields**:
  - `ticket_number`: Human-readable ID
  - `status`: "open", "closed", "pending", "waiting"
  - `priority`: String "1"-"5" (1=highest priority)
  - `receipt_type`: "web", "email", "portal"
  - `created_at`, `updated_at`, `closed_at`: ISO 8601 datetime strings
- **Nested Data**:
  - `Comments[]`: All ticket communications and status changes
  - `CustomAttributes[]`: Values for custom fields

### Comments
- **Purpose**: Complete audit trail of ticket activity
- **Key Fields**:
  - `body`: Comment content
  - `is_public`: Visible to end users (true) or internal only (false)
  - `action`: Type of action performed
- **Notes**: Each comment represents a discrete event in the ticket lifecycle

### Organizations
- **Purpose**: Departments or client organizations
- **Key Fields**:
  - `name`: Organization name
  - `portal_enabled`: Whether end-user portal is active
  - `wants_automatic_assignment`: Auto-assignment preference

### Custom Attributes
- **Purpose**: Custom field definitions for extended ticket information
- **Key Fields**:
  - `name`: Internal field identifier
  - `label`: Display label shown to users
  - `attr_type`: Field type (text_field, textarea, dropdown, checkbox, date, number)
  - `options[]`: Available choices for dropdown fields
- **Usage**: Actual values are stored in `tickets[].CustomAttributes[]`

## Working with the Data

### For Data Analysis
1. **Join Data**: Use `import_id` fields to relate data across arrays
2. **Time Analysis**: Parse ISO 8601 datetime strings for temporal analysis
3. **Status Tracking**: Monitor `status_changed_at` for ticket lifecycle analysis
4. **Performance Metrics**: Use `close_time_secs` for resolution time analysis

### For Import/Migration
1. **Preserve IDs**: Maintain `import_id` values for data integrity
2. **Dependency Order**: Import in this sequence: users → organizations → categories/custom_attributes → tickets
3. **Validate**: Use the JSON schema to ensure data integrity
4. **Handle Nulls**: Many optional fields may be null

### For Integration Development
1. **API Patterns**: Structure mimics typical help desk API responses
2. **Timestamps**: All timestamps are in ISO 8601 format
3. **Boolean Fields**: Use explicit true/false values
4. **Enumerations**: Respect enum values for status, priority, and type fields

## Common Query Patterns

### Find All Tickets for a User
```javascript
const userTickets = tickets.filter(ticket => 
  ticket.created_by === userId || ticket.assigned_to === userId
);
```

### Get Ticket Activity Timeline
```javascript
const timeline = ticket.Comments.map(comment => ({
  timestamp: comment.created_at,
  user: comment.created_by,
  action: comment.action,
  public: comment.is_public,
  content: comment.body
}));
```

### Calculate Resolution Times
```javascript
const resolutionTimes = tickets
  .filter(t => t.status === 'closed' && t.close_time_secs)
  .map(t => t.close_time_secs);
```

## Data Quality Notes

### Expected Anomalies
- Some users may have incomplete name information
- Ticket comments may contain system-generated entries
- Custom attribute values may be null
- Organization assignments may be inconsistent

### Data Validation
- Use the provided JSON schema for structural validation
- Verify cross-references between related entities
- Check datetime formats are consistent
- Ensure required fields are present

## Performance Considerations

### Large File Handling
- File size can exceed 250MB for active systems
- Consider streaming JSON parsers for processing
- Split data by entity type for parallel processing
- Use database imports for large-scale analysis

### Memory Management
- Process one entity type at a time
- Use pagination for ticket data
- Consider data sampling for initial analysis

## Security and Privacy

### Sensitive Data
- User emails and names are PII
- Ticket descriptions may contain sensitive information
- Comments may include passwords or confidential data
- Handle with appropriate security measures

### Access Controls
- Restrict access to authorized personnel
- Consider data anonymization for development
- Maintain audit trails for data access
- Follow organizational data retention policies

## Schema Validation

To validate the JSON file:
```bash
# Using ajv CLI
ajv validate -s spiceworks_schema.json -d ticket_export.json

# Using Python jsonschema
python -c "
import jsonschema, json
with open('spiceworks_schema.json') as f1, open('ticket_export.json') as f2:
    schema = json.load(f1)
    data = json.load(f2)
    jsonschema.validate(data, schema)
    print('Validation successful')
"
```

## Support

For questions about this data structure:
1. Consult the JSON schema (`spiceworks_schema.json`)
2. Review the field descriptions in this document
3. Examine sample data for understanding field contents
4. Contact your Spiceworks administrator for system-specific questions