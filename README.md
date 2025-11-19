# Aircall n8n MCP Server Workflow

This repository contains a comprehensive n8n MCP (Model Context Protocol) Server workflow for integrating with the Aircall API.

## Overview

The workflow provides AI-powered tools to interact with various Aircall API endpoints, enabling automated contact management, call handling, user management, SMS messaging, and team operations.

## Workflow Structure

The workflow consists of:
- **1 MCP Server Trigger**: Entry point for AI tool requests
- **17 HTTP Request Tool Nodes**: Each node corresponds to a specific Aircall API endpoint

## Available Tools

### Contact Management
1. **contact_search** - Search for contacts by email or phone number
2. **contact_get** - Get a specific contact by ID
3. **contact_create** - Create a new contact

### Call Management
4. **calls_list** - List all calls with optional date range filtering
5. **call_get** - Get details of a specific call by ID
6. **calls_search** - Search for calls by phone number and date range
7. **call_comment** - Add a comment to a call
8. **call_tag** - Add tags to a call

### User Management
9. **users_list** - List all users in the account
10. **user_get** - Get details of a specific user by ID
11. **user_availability** - Check availability status of a user
12. **user_start_call** - Start an outbound call from a user

### Number Management
13. **numbers_list** - List all phone numbers in the account
14. **number_get** - Get details of a specific phone number by ID
15. **send_sms** - Send an SMS message from an Aircall number

### Team Management
16. **teams_list** - List all teams in the account
17. **team_get** - Get details of a specific team by ID

## Authentication

The workflow uses HTTP Basic Authentication. You need to update the Authorization header in each HTTP node with your Aircall API credentials:

```
Authorization: Basic <base64_encoded_api_id:api_token>
```

**IMPORTANT**: Replace the existing Authorization header value with your own credentials. The current value in the workflow is a placeholder.

### Getting Your Aircall API Credentials

1. Log in to your Aircall dashboard
2. Navigate to Settings > Integrations > API Keys
3. Generate or copy your API ID and API Token
4. Encode them in base64 format: `base64encode(api_id:api_token)`
5. Replace the Authorization header value in all HTTP nodes

## API Base URL

All endpoints use the base URL: `https://api.aircall.io/v1`

## Installation

1. Import the `aircall-mcp-workflow.json` file into your n8n instance
2. Update all Authorization headers with your Aircall API credentials
3. Activate the workflow

## Usage Examples

### Search for a Contact
```
Tool: contact_search
Parameters:
- email: "example@email.com"
- phone_number: "+1234567890"
```

### Create a New Contact
```
Tool: contact_create
Parameters:
- contact_data: {
    "first_name": "John",
    "last_name": "Doe",
    "phone_numbers": [{"label": "Work", "value": "+1234567890"}],
    "emails": [{"label": "Work", "value": "john@example.com"}],
    "company_name": "Acme Inc"
  }
```

### Start an Outbound Call
```
Tool: user_start_call
Parameters:
- user_id: "123456"
- to_number: "+1234567890"
```

### Send an SMS
```
Tool: send_sms
Parameters:
- number_id: "789012"
- to_number: "+1234567890"
- message: "Hello from Aircall!"
```

## API Documentation

For detailed information about each endpoint, refer to the official Aircall API documentation:
- [Aircall Developer Portal](https://developer.aircall.io/)
- [API References](https://developer.aircall.io/api-references/)

## Workflow Features

- **AI-Powered**: Uses n8n's MCP trigger to expose all tools to AI assistants
- **Comprehensive Coverage**: Includes 17 different Aircall API operations
- **Flexible Parameters**: All parameters are dynamically generated using n8n's `$fromAI()` function
- **RESTful Design**: Follows Aircall's REST API conventions
- **Easy to Extend**: Add new HTTP nodes for additional endpoints as needed

## Node Connections

All HTTP Request Tool nodes are connected to the MCP Server Trigger via the `ai_tool` connection type, making them available as tools to AI assistants.

## Troubleshooting

### Authentication Errors
- Ensure your API credentials are correctly encoded in base64
- Verify your API key has the necessary permissions
- Check if your API key is still active

### Rate Limiting
- Aircall API has rate limits; implement appropriate throttling if making many requests
- Monitor your API usage in the Aircall dashboard

### Parameter Validation
- Ensure required parameters are provided for each tool
- Check parameter formats (e.g., phone numbers should include country code)
- Timestamps should be in Unix format (seconds since epoch)

## License

This workflow is provided as-is for integration with the Aircall API.

## Support

For API-related issues, contact Aircall support or refer to their documentation.
For n8n-related issues, consult the n8n community forums.
