# LogisticsCRM User Guide

**Welcome to LogisticsCRM!**

This comprehensive guide will help you understand how to use the LogisticsCRM application effectively. This application helps you manage your business relationships, track customer interactions, manage deals, set reminders, and generate comprehensive reports.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Login & Authentication](#login--authentication)
3. [Dashboard](#dashboard)
4. [User Management](#user-management)
5. [Managing Companies](#managing-companies)
6. [Managing Contacts](#managing-contacts)
7. [Hot Leads](#hot-leads)
8. [Map Users (Assign Contacts)](#map-users-assign-contacts)
9. [Reporting](#reporting)
10. [Deals Management](#deals-management)
11. [Reminders](#reminders)
12. [My Report](#my-report)
13. [Team Report](#team-report)
14. [Business Intelligence Reports](#business-intelligence-reports)
15. [Chat](#chat)
16. [Marketing Management](#marketing-management)
17. [Settings](#settings)
18. [Tips & Best Practices](#tips--best-practices)

---

## Getting Started

### What is LogisticsCRM?

LogisticsCRM is a comprehensive Customer Relationship Management system designed specifically for logistics and business operations. It helps you:

- **Organize** all your company and contact information in one centralized location
- **Track** interactions with clients through detailed reporting and timeline views
- **Manage** deals from initial contact through to won or lost status
- **Assign** contacts to team members for better workload distribution
- **Monitor** business activities with comprehensive analytics and BI reports
- **Collaborate** with your team through integrated chat functionality
- **Set Reminders** for follow-ups and important tasks
- **Generate Reports** for individual, team, and business intelligence analysis

### System Requirements

- **Internet Browser**: Google Chrome (recommended), Firefox, Safari, or Edge (latest version)
- **Internet Connection**: Stable broadband connection required
- **Screen Resolution**: 1280x720 or higher (1920x1080 recommended)
- **Operating System**: Windows 7+, macOS 10.12+, or modern Linux distribution

### User Roles

The system has different user roles with varying access levels:

- **User**: Basic access to manage assigned contacts and create reports
- **Admin**: Can manage users, roles, and has additional permissions
- **Super Admin**: Full system access including all administrative functions

---

## Login & Authentication

### How to Access the Application

1. Open your web browser
2. Enter the application URL provided by your administrator
3. You will see the login page

### Logging In

1. **Enter Your Credentials**:
   - **Email**: Type your work email address
   - **Password**: Enter your password (case-sensitive)

2. **Click "Sign In"** button

3. If your credentials are correct, you'll be redirected to the Dashboard

### Forgot Password?

1. Click on **"Forgot Password?"** link below the login button
2. Enter your registered email address
3. Click **"Send Reset Link"**
4. Check your email inbox for password reset instructions
5. Follow the link in the email to create a new password

### Logout

To log out safely:
1. Click on your **profile icon** in the top-right corner
2. Select **"Sign Out"** from the dropdown menu

---

## Dashboard

After logging in, you'll see the **Dashboard** - your home screen showing an overview of your activities.

### Understanding the Dashboard

The dashboard displays:

- **Welcome Message**: Shows your name and current date
- **Quick Statistics**: Summary cards showing key metrics
- **Recent Activities**: Latest updates and actions
- **Navigation Menu**: Located on the left side to access different sections

### Navigation Menu

The left sidebar contains all main sections:

- **Dashboard** 🏠: Your home screen with statistics and quick actions
- **User Management** 👥: Manage users, roles, grades, divisions, designations, branches, and map users (Admin only)
- **Companies** 🏢: Manage company records
- **Contacts** 👤: Manage contact persons
- **Hot Leads** 🔥: Manage and convert high-priority leads
- **Reporting** 📊: Create and view client activity and general reports
- **Deals** 💼: Track and manage business deals through their lifecycle
- **Reminders** ⏰: Set and manage task reminders and follow-ups
- **My Report** 📄: View your personal activity reports
- **Team Report** 👥: View reports of your team members (Manager/Admin)
- **BI Reports** 📈: Business Intelligence reports including daily, deal, general, and custom reports
- **Chat** 💬: Real-time team communication
- **Marketing Management** 📣: Manage external leads and marketing campaigns
- **Settings** ⚙️: Configure system preferences and personal settings

---

## User Management

**Note**: This section is only accessible to Administrators and Super Admins.

### What is User Management?

User Management is a comprehensive module that allows administrators to manage all aspects of the team structure including users, roles, grades, divisions, designations, branches, and contact assignments.

### Users

#### Viewing Users

1. Click **"User Management"** in the left menu
2. Select **"Users"**
3. You'll see a list showing:
   - Employee ID
   - Name
   - Email
   - Designation
   - Division
   - Branch
   - Grade
   - Role
   - Status (Active/Inactive)
   - Action buttons

#### Creating a New User

1. Click **"+ New User"** button
2. Fill in the user details:

   **Personal Information:**
   - First Name (Required)
   - Last Name (Required)
   - Employee ID (Required): Unique identifier
   - Email Address (Required): Used for login
   - Mobile Number (Required)

   **Work Information:**
   - Designation (Required): Job title
   - Division (Required): Department (HO, Sales, Operations, etc.)
   - Branch (Required): Office location
   - Grade (Required): Employee grade level (affects permissions)
   - Role (Required): User, Admin, or Super Admin
   - Date of Joining (Required)

   **Account Settings:**
   - Password (Required): Minimum 6 characters, must include letters and numbers
   - Status: Active (can log in) or Inactive (blocked)

3. Click **"Save"** to create the user
4. The new user can now log in with their email and password

#### Editing User Information

1. Click the **edit icon** (✏️) next to any user
2. Modify the necessary information
3. **Note**: Employee ID and email cannot be changed after creation
4. Click **"Update"** to save changes

#### Deactivating a User

When an employee leaves or needs temporary access removal:

1. Edit the user account
2. Change **Status** to "Inactive"
3. Click **"Update"**
4. The user will immediately lose access to the system
5. All their existing data remains intact

### Roles

Roles define what users can do in the system.

#### Viewing Roles

1. Go to **User Management** → **"Roles"**
2. You'll see all available roles with their permissions

#### Creating a New Role

1. Click **"+ New Role"** button
2. Enter:
   - **Role Name** (Required): e.g., "Sales Manager", "Regional Head"
   - **Description**: What this role is for
   - **Permissions**: Check boxes for allowed actions
     - View/Create/Edit/Delete Companies
     - View/Create/Edit/Delete Contacts
     - View/Create/Edit/Delete Deals
     - Access Reports
     - Manage Users (Admin only)
     - Etc.

3. Click **"Save"**

### Grades

Employee grades define hierarchical levels in the organization.

#### Managing Grades

1. Go to **User Management** → **"Grades"**
2. You'll see a list of all grades (e.g., G1, G2, G3, M1, M2)
3. Click **"+ New Grade"** to add:
   - Grade Code (Required): e.g., "M1"
   - Grade Name (Required): e.g., "Manager Level 1"
   - Description: Grade responsibilities

### Divisions

Divisions represent different departments in your organization.

#### Managing Divisions

1. Go to **User Management** → **"Divisions"**
2. Common divisions include:
   - HO (Head Office)
   - Sales
   - Operations
   - Marketing
   - Finance
   - IT Support

3. Click **"+ New Division"** to add a new department
4. Enter Division Name and Description
5. Click **"Save"**

### Designations

Job titles and positions.

#### Managing Designations

1. Go to **User Management** → **"Designations"**
2. Examples: Assistant Manager, Manager, Senior Manager, Vice President
3. Click **"+ New Designation"** to add
4. Enter designation details and click **"Save"**

### Branches

Office locations where employees work.

#### Managing Branches

1. Go to **User Management** → **"Branch"**
2. Examples: Mumbai, Delhi, Bangalore, Chennai
3. Click **"+ New Branch"** to add
4. Enter:
   - Branch Name (Required)
   - Branch Code (Required)
   - Address
   - City, State, Country
   - Contact Number

5. Click **"Save"**

### Map User

See the dedicated **[Map Users](#map-users-assign-contacts)** section below for detailed instructions on assigning contacts to team members.

---

## Managing Companies

### What are Companies?

Companies are the organizations you do business with. Each company record stores important information like contact details, industry type, and rating.

### Viewing Companies

1. Click **"Companies"** in the left menu
2. You'll see a list of all companies in a table format
3. The table shows:
   - Company Name
   - Company Type
   - Industry
   - Phone Number
   - Email
   - Location (City, State, Country)
   - Rating Category
   - Action buttons

### Searching for Companies

1. Use the **search box** at the top of the company list
2. Type any keyword (company name, city, email, etc.)
3. Results appear automatically as you type
4. Click the **X** icon to clear the search

### Creating a New Company

1. Click the **"+ New Company"** button (top-right corner)
2. Fill in the company details:

   **Basic Information:**
   - Company Name (Required)
   - Company Type (Required): Choose from dropdown (Proprietorship, Partnership, LLP, etc.)
   - Industry Type (Required): Select the business industry
   - Stock Symbol (Optional): If publicly traded

   **Contact Information:**
   - Phone Number (Required)
   - Email (Required)
   - Website (Optional)

   **Address:**
   - Country
   - State
   - City

3. Click **"Save"** button to create the company
4. Click **"Cancel"** to discard changes

### Viewing Company Details

1. Click the **eye icon** (👁️) in the Actions column
2. A detailed view opens showing:
   - All company information
   - Rating details
   - Activity history
   - Associated contacts

3. Click **"Back"** to return to the company list

### Editing a Company

1. Click the **edit icon** (✏️) in the Actions column
2. Modify the information you want to change
3. Click **"Update"** to save changes
4. Click **"Cancel"** to discard changes

### Rating a Company

Companies can be rated to help prioritize your business relationships:

1. Open the company details page
2. Look for the **"Rate Company"** section
3. Select a **Rating Category** (A+, A, B+, B, C, D)
4. Add **Rating Remarks** to explain the rating
5. Click **"Submit Rating"**

### Pagination

- If there are many companies, they're shown in pages
- Use **Previous/Next** buttons at the bottom
- Select number of items to show per page (10, 25, 50, 100)

---

## Managing Contacts

### What are Contacts?

Contacts are individual people associated with companies. They are your primary point of communication with client organizations.

### Viewing Contacts

1. Click **"Contacts"** in the left menu
2. You'll see all contacts in a table showing:
   - Company Name
   - Contact Name
   - Email
   - Mobile Number
   - City
   - RFQ Status
   - Action buttons

### Searching for Contacts

1. Use the **search box** at the top
2. Type contact name, company name, email, or mobile
3. Results filter automatically

### Creating a New Contact

1. Click **"+ New Contact"** button (top-right)
2. Fill in the contact form:

   **Personal Information:**
   - First Name (Required)
   - Last Name (Required)
   - Gender
   - Designation (Job Title)
   - Department

   **Contact Information:**
   - Email (Required)
   - Mobile Number (Required)
   - Phone Number

   **Company Association:**
   - Company (Required): Select from dropdown or search

   **Address:**
   - Country
   - State  
   - City

   **Additional Information:**
   - Lead Source: How you found this contact
   - Facebook Profile (Optional)
   - Twitter Profile (Optional)

3. Click **"Save"** to create the contact
4. Click **"Cancel"** to discard

### Viewing Contact Details

1. Click the **eye icon** (👁️) next to any contact
2. You'll see comprehensive contact information:
   - Personal details
   - Company information
   - Contact information
   - Address
   - Social media profiles
   - Contact owner (which team member manages this contact)
   - Contact ID
   - RFQ Status

3. Click **"Back to List"** to return

### Editing a Contact

1. Click the **edit icon** (✏️) next to any contact
2. Update the information you need to change
3. Click **"Update"** to save
4. Click **"Cancel"** to discard changes

### Understanding RFQ Status

RFQ (Request for Quotation) Status shows where the contact is in your sales process:

- **Lead**: Initial interest
- **Qualified**: Verified as potential customer
- **Quotation Sent**: Proposal submitted
- **Under Negotiation**: Discussing terms
- **Won**: Successfully closed deal
- **Lost**: Opportunity lost

---

## Map Users (Assign Contacts)

### What is Map Users?

Map Users allows you to assign contacts to specific team members. This ensures everyone knows who is responsible for which client relationships.

### How to Assign Contacts

1. Click **"Map User"** in the left menu
2. You'll see two main sections:

   **Left Side: Available Contacts**
   - Shows all contacts that can be assigned
   - Use search box to find specific contacts
   - Check the boxes next to contacts you want to assign

   **Right Side: Team Members**
   - Shows all users in your organization
   - Use search to find specific team members

3. **Assigning Process**:
   - Select one or more contacts from the left side
   - Click on a **team member** on the right side
   - A confirmation dialog appears
   - Review the assignment details
   - Click **"Confirm"** to complete the assignment
   - Click **"Cancel"** to abort

### Tips for Map Users

- You can assign multiple contacts at once to the same person
- Use the search function to quickly find contacts or users
- Regularly review assignments to ensure proper distribution
- Check the contact count next to each user to balance workload

---

## Hot Leads

### What are Hot Leads?

Hot Leads are high-priority potential customers who have shown strong interest in your services but haven't been converted to formal contacts yet. This feature helps you quickly capture and convert promising leads into the CRM system.

### Viewing Hot Leads

1. Click **"Hot Leads"** from the left menu
2. You'll see a table with:
   - Company Name
   - Contact Person Name
   - Mobile Number
   - Email Address
   - Source (how the lead was captured)
   - Status (New, Contacted, Qualified)
   - Created Date
   - Action buttons

### Adding a New Hot Lead

1. Click **"+ Add Lead"** button
2. Fill in the lead information:
   - Company Name (Required)
   - Contact Person Name (Required)
   - Mobile Number (Required)
   - Email Address
   - Source (Website, Referral, Event, Cold Call, etc.)
   - Notes: Any additional information

3. Click **"Save"**
4. The lead will appear in your Hot Leads list

### Converting a Lead to Contact

When a hot lead is qualified and ready to be worked on:

1. Click the **"Convert"** button next to the lead
2. The system will open a Contact Form pre-filled with the lead information
3. Complete any additional required contact fields
4. Select or create the company record
5. Click **"Save"**
6. The lead is now a full contact in your CRM and will be removed from Hot Leads

**Tip**: Converting to contact allows you to track full relationship history, reports, and deals.

### Assigning Hot Leads

Managers can assign leads to team members:

1. Click the **"Assign"** icon next to a lead
2. Select the team member from the dropdown
3. Click **"Assign"**
4. The assigned user will see this lead in their Hot Leads list

### Search and Filters

- Use the **search bar** to find leads by company name or contact name
- Filter by **Status** to see New, Contacted, or Qualified leads
- Filter by **Source** to analyze lead generation channels

---

## Deals Management

### What is a Deal?

A Deal represents a business opportunity or sales pipeline item. Track deals from initial quote through won or lost status.

### Deal Dashboard

1. Click **"Deals"** from the left menu
2. The dashboard shows three key metrics:
   - **Won**: Successfully closed deals ✅
   - **Lost**: Deals that didn't convert ❌
   - **In Progress**: Active deals being worked on 🔄

3. Click on any metric to see the filtered list of deals

### Viewing All Deals

The main deals page displays:
- Deal Name
- Company
- Contact Person
- Deal Value (Amount)
- Stage (Prospecting, Qualification, Proposal, Negotiation, Closed Won, Closed Lost)
- Expected Close Date
- Owner (assigned team member)
- Action buttons

### Creating a New Deal

1. Click **"+ New Deal"** button
2. Fill in deal information:

   **Basic Information:**
   - Deal Name (Required): e.g., "Container Shipment - ABC Corp"
   - Company (Required): Select from dropdown
   - Contact Person (Required): Select contact from company
   - Deal Owner: Assigned team member (defaults to you)

   **Financial Information:**
   - Deal Value (Required): Estimated amount
   - Currency: USD, EUR, INR, etc.
   - Probability: Percentage chance of closing (0-100%)

   **Timeline:**
   - Expected Close Date (Required)
   - Stage (Required): Current stage in sales pipeline
     - Prospecting
     - Qualification
     - Proposal Sent
     - Negotiation
     - Closed Won
     - Closed Lost

   **Additional Details:**
   - Notes: Any relevant information
   - Competitors: Other companies bidding
   - Next Steps: What needs to happen next

3. Click **"Save"**

### Updating Deal Progress

As deals move through the pipeline:

1. Click the **edit icon** next to the deal
2. Update the **Stage** to reflect current status
3. Update **Probability** if likelihood has changed
4. Add **Notes** about recent activities or changes
5. Click **"Update"**

### Marking a Deal as Won

1. Edit the deal
2. Change **Stage** to "Closed Won"
3. Enter the **Actual Close Date**
4. Confirm the **Final Deal Value**
5. Click **"Update"**
6. The deal moves to the "Won" section

### Marking a Deal as Lost

1. Edit the deal
2. Change **Stage** to "Closed Lost"
3. Enter the **Lost Reason**: Price, Competition, Timing, No Response, etc.
4. Add **Notes** explaining why it was lost
5. Click **"Update"**
6. This helps analyze why deals don't close

### Deal Filters and Search

- **Search** by deal name, company, or contact
- **Filter by Stage** to focus on specific pipeline phases
- **Filter by Owner** to see your team's deals
- **Filter by Date Range** for reporting periods
- **Sort** by deal value, close date, or probability

---

## Reminders

### What are Reminders?

Reminders help you manage tasks, follow-ups, and to-do items. Never miss an important call, meeting, or deadline.

### Reminder Dashboard

1. Click **"Reminders"** from the left menu
2. You'll see a badge showing the count of pending reminders
3. The dashboard has five categories:

   **Priority** ⭐: High-priority tasks marked urgent
   
   **Today** 📅: Tasks due today
   
   **Scheduled** 🗓️: Future tasks with specific dates
   
   **Done** ✅: Completed tasks
   
   **Deleted** 🗑️: Removed tasks (recoverable)

### Creating a New Reminder

1. Click **"+ New Reminder"** button
2. Fill in the task details:

   **Task Information:**
   - Title (Required): Brief description (e.g., "Follow up with ABC Corp")
   - Description: Detailed notes about what needs to be done
   - Priority: Low, Medium, High, Urgent

   **Scheduling:**
   - Due Date (Required): When the task should be completed
   - Due Time: Specific time if needed
   - Reminder Time: When to receive notification (5 min, 15 min, 30 min, 1 hour before)

   **Related Records:**
   - Company: Link to company record
   - Contact: Link to contact person
   - Deal: Link to related deal

   **Additional:**
   - Assigned To: Team member responsible (defaults to you)
   - Tags: Categories like "Follow-up", "Meeting", "Call", "Email"

3. Click **"Save"**

### Viewing Reminders by Category

**Priority Tasks:**
- Click the **"Priority"** tab
- Shows all high and urgent priority reminders
- Sort by due date to tackle most urgent first

**Today's Tasks:**
- Click the **"Today"** tab
- Automatically shows tasks due today
- Focus on completing these before end of day

**Scheduled Tasks:**
- Click the **"Scheduled"** tab
- View all future tasks organized by date
- Plan your upcoming week/month

### Completing a Reminder

When you finish a task:

1. Find the reminder in your list
2. Click the **checkbox** ✓ or **"Mark as Done"** button
3. The reminder moves to the **"Done"** tab
4. Completed date is automatically recorded

### Editing a Reminder

1. Click the **edit icon** (✏️) next to any reminder
2. Modify the details (date, priority, description, etc.)
3. Click **"Update"**

### Deleting a Reminder

1. Click the **delete icon** (🗑️) next to the reminder
2. Confirm deletion
3. The reminder moves to **"Deleted"** tab
4. To permanently remove: Go to Deleted tab → Click **"Delete Forever"**
5. To recover: Go to Deleted tab → Click **"Restore"**

### Reminder Notifications

- You'll receive notifications based on your reminder time settings
- A browser notification will appear
- The reminder badge count in the menu will update
- Email notifications may be sent (check Settings)

### Filtering Reminders

- **Search** by title or description
- **Filter by Priority** to see urgent items
- **Filter by Assigned User** to view team tasks
- **Filter by Company/Contact** to see all tasks related to a specific record
- **Filter by Date Range** for reporting

**Tips:**
- Set realistic due dates to avoid overwhelming your list
- Use Priority for truly urgent items only
- Add detailed descriptions so you remember context later
- Link reminders to companies/contacts for full relationship view
- Review "Done" tasks to track your productivity

---

## My Report

### What is My Report?

My Report shows a comprehensive view of all your personal activities across the CRM, including client reports, general reports, deals, and task completion.

### Accessing My Report

1. Click **"My Report"** from the left menu
2. You'll see your activity summary dashboard

### Report Sections

**Activity Overview:**
- Total client meetings this month
- Total reports submitted
- Deals created/updated
- Tasks completed
- Hours logged

**Client Activity:**
- Lists all companies and contacts you've reported on
- Shows frequency of interactions
- Displays last contact date
- Click any item to see detailed reporting timeline

**General Work Reports:**
- Your non-client work activities (Leave, Training, Meetings, etc.)
- Organized by date
- Shows work type distribution

**Deal Activity:**
- Deals you own or contributed to
- Current stage of each deal
- Recent updates and progress

**Task Completion:**
- Reminders completed
- On-time vs delayed completion rates
- Outstanding tasks

### Filtering Your Report

- **Date Range**: Today, This Week, This Month, Last Month, Custom Range
- **Activity Type**: Client Reports, General Reports, Deals, Tasks
- **Export**: Download your report as PDF or Excel

**Use Cases:**
- Prepare for performance reviews
- Track your own productivity
- Share accomplishments with management
- Identify areas needing more attention

---

## Team Report

**Note**: This section is accessible to Managers, Admins, and Super Admins only.

### What is Team Report?

Team Report provides aggregated views of your team members' activities, helping managers monitor productivity, identify bottlenecks, and support their teams effectively.

### Accessing Team Report

1. Click **"Team Report"** from the left menu
2. You'll see activity data for all users you manage

### Report Views

**Team Activity Dashboard:**
- Shows each team member with their key metrics
- Total client meetings
- Reports submitted
- Deals in progress
- Task completion rate
- Client coverage (unique companies/contacts visited)

**Individual Team Member Reports:**
1. Click on any team member's name
2. View their detailed activity (same as My Report view)
3. See their client coverage, work reports, deals, and tasks

**Comparative Analysis:**
- Side-by-side metrics for all team members
- Identify top performers
- Spot team members who may need support
- Fair workload distribution check

**Activity Timeline:**
- Visual timeline showing team's daily activities
- See who visited which clients on specific dates
- Identify coverage gaps or overlaps

### Team Report Filters

- **Date Range**: This Week, This Month, Last Quarter, Custom
- **Team Member**: Select specific users or view all
- **Activity Type**: Client Reports, General Reports, Deals, Tasks
- **Location/Branch**: Filter by office location
- **Division**: Filter by department

### Exporting Team Data

1. Select desired filters
2. Click **"Export"** button
3. Choose format: PDF (formatted report) or Excel (raw data)
4. Use for presentations, performance reviews, or further analysis

**Management Use Cases:**
- Weekly/monthly team reviews
- Performance evaluations
- Resource allocation decisions
- Training needs identification
- Client coverage optimization
- Sales pipeline monitoring

---

## Business Intelligence Reports

**Note**: This section is accessible based on your role and permissions.

### What are Business Intelligence Reports?

Business Intelligence (BI) Reports provide data-driven insights into your business operations, helping you make informed decisions. These reports aggregate data from across the CRM to show trends, performance metrics, and actionable insights.

### Types of BI Reports

The system offers four types of BI Reports:

1. **Daily Report**: Daily activity summary across the team
2. **Deal Report**: Sales pipeline and deal conversion analytics
3. **General Report**: Consolidated work activity report
4. **Custom Report**: Build your own reports with custom filters and parameters

### Daily Report

Shows day-by-day activity across your team.

**Accessing Daily Report:**
1. Click **"BI Reports"** in the left menu
2. Select **"Daily Report"**

**What You'll See:**
- Date range selector at the top
- Summary cards showing:
  - Total client meetings
  - Total reports submitted
  - Active users for the day
  - Companies visited

**Daily Activity Table:**
- Each row represents one day
- Columns show:
  - Date
  - Number of client visits
  - Number of reports
  - Top performing team members
  - Companies covered

**Using Daily Report:**
- Compare activity across different days
- Identify busy vs slow periods
- Spot patterns in client interactions
- Plan resource allocation

**Filters:**
- Date Range: Last 7 days, Last 30 days, Last quarter, Custom
- Division: Filter by department
- Branch: Filter by office location
- User: Filter by specific team member

**Export Options:**
- Download as PDF for presentations
- Export to Excel for further analysis

### Deal Report

Analyzes your sales pipeline and deal conversion performance.

**Accessing Deal Report:**
1. Click **"BI Reports"** → **"Deal Report"**

**Key Metrics:**
- **Deal Funnel Visualization**: Shows deals at each stage
  - Prospecting (top of funnel)
  - Qualification
  - Proposal Sent
  - Negotiation
  - Closed Won/Lost (bottom of funnel)

- **Conversion Rates**: Percentage moving from one stage to next
- **Average Deal Value**: By stage and overall
- **Time in Stage**: How long deals spend at each stage
- **Win Rate**: Percentage of closed deals that were won
- **Lost Deal Analysis**: Common reasons deals are lost

**Deal Performance by:**
- Team Member: Who's closing the most deals?
- Company: Which clients generate most business?
- Industry: Which industries are most profitable?
- Time Period: Monthly, quarterly, yearly trends

**Using Deal Report:**
- Identify bottlenecks in your sales process
- Forecast revenue based on pipeline
- Coach team members with low conversion rates
- Focus on high-value opportunities
- Understand why deals are being lost

**Filters:**
- Date Range: Deal creation date or expected close date
- Stage: Filter by specific pipeline stage
- Owner: Filter by deal owner
- Deal Value Range: Focus on high-value deals
- Industry: Filter by company industry

### General Report

Provides overview of all work activities, both client-facing and internal.

**Accessing General Report:**
1. Click **"BI Reports"** → **"General Report"**

**What You'll See:**

**Work Type Distribution:**
- Pie chart showing breakdown of activities:
  - Client Meetings
  - Leave
  - Training
  - Administrative Work
  - Holidays
  - Meetings
  - Other

**Productivity Metrics:**
- Average reports per user per day
- Most active users
- Users with no activity (need attention)
- Work type trends over time

**Team Utilization:**
- Shows how team time is being spent
- Identifies if too much time is non-client work
- Helps in capacity planning

**Using General Report:**
- Understand team productivity patterns
- Plan training schedules
- Balance workload across team
- Identify users who may need support

**Filters:**
- Date Range
- User/Team
- Work Type
- Division/Branch

### Custom Report

Build your own reports with custom parameters.

**Accessing Custom Report:**
1. Click **"BI Reports"** → **"Custom Report"**
2. Click **"+ New Custom Report"**

**Building a Custom Report:**

**Step 1: Select Data Source**
- Companies
- Contacts
- Deals
- Reports (Client & General)
- Users
- Reminders/Tasks

**Step 2: Choose Fields**
Select which columns you want to see:
- Check boxes for desired fields
- Drag to reorder columns
- Examples: Name, Date, Status, Value, Owner, etc.

**Step 3: Apply Filters**
- Date Range: Specific period
- Status: Active, Inactive, Won, Lost, etc.
- User: Specific team members
- Company/Industry: Focus on segments
- Custom Conditions: Greater than, Less than, Contains, etc.

**Step 4: Group By (Optional)**
- Group results by: User, Company, Date, Status, etc.
- Aggregations: Count, Sum, Average, Min, Max

**Step 5: Sort**
- Choose sort field
- Ascending or Descending

**Step 6: Name and Save**
- Give your report a meaningful name
- Add description
- Save for future use
- Share with team members

**Example Custom Reports You Can Create:**
- "Contacts with No Activity in 30 Days"
- "High-Value Deals Expected to Close This Month"
- "Users with Most Client Visits by Region"
- "Companies by Rating and Last Contact Date"
- "Monthly Sales Performance by Division"

**Saved Custom Reports:**
- Access anytime from the Custom Report page
- Click **"My Reports"** to see your saved reports
- Click **"Shared Reports"** to see team reports
- Run with one click
- Edit or delete as needed

**Scheduling Reports:**
- Set reports to run automatically (daily, weekly, monthly)
- Receive results via email
- Great for routine monitoring

---

## Chat

### What is Chat?

The built-in Chat feature allows real-time communication with your team members without leaving the CRM system.

### Accessing Chat

1. Click **"Chat"** from the left menu
2. Your chat interface opens with:
   - List of conversations on the left
   - Active chat in the center
   - User status/info on the right (if applicable)

### Starting a New Conversation

1. Click the **"+"** or **"New Chat"** button
2. Search for a team member by name
3. Select the person
4. Type your message in the text box at the bottom
5. Press **Enter** or click **Send**

### Chat Features

**One-on-One Messaging:**
- Private conversations with individual team members
- Message history is saved
- See when messages were sent
- Know if message was read (read receipts)

**Online Status:**
- Green dot: User is online
- Gray dot: User is offline
- Away/Busy status indicators

**Message Types:**
- **Text**: Regular messages
- **Files**: Attach documents, images
- **Links**: Share URLs (automatically clickable)
- **Mentions**: Use @username to notify specific person in group chats

**Search:**
- Search message history
- Find specific conversations quickly

**Notifications:**
- Browser notifications when you receive a message
- Sound alert (can be disabled in Settings)
- Unread message count badge

### Best Practices for Chat

- Use chat for quick questions and updates
- For important decisions, follow up with email or document
- Keep messages professional and clear
- Use company chat for work-related communication only
- Respect "Away" or "Busy" status of colleagues

---

## Marketing Management

**Note**: This section is accessible based on your role (typically Marketing team and Managers).

### What is Marketing Management?

Marketing Management helps you track and manage external lead generation campaigns and incoming inquiries from various marketing channels.

### External Leads

**What are External Leads?**
External leads are potential customers who express interest through marketing channels like:
- Website contact forms
- Email campaigns
- Social media
- Trade shows and events
- Webinars
- Advertising campaigns

**Accessing External Leads:**
1. Click **"Marketing Management"** in the left menu
2. Select **"External Leads"**

**Viewing External Leads:**
You'll see a table with:
- Lead Source (Website, Facebook, LinkedIn, Event, etc.)
- Company Name
- Contact Person
- Email
- Phone
- Inquiry Date
- Status (New, Contacted, Qualified, Disqualified, Converted)
- Assigned To
- Action buttons

**Processing External Leads:**

**Step 1: Review New Leads**
- Check **"New"** status leads daily
- Read inquiry details and requirements
- Assess lead quality

**Step 2: Initial Contact**
- Update status to **"Contacted"**
- Record first touch (call, email, meeting scheduled)
- Add notes about the conversation

**Step 3: Qualification**
- Determine if lead is genuine opportunity
- Check budget, timeline, decision-maker access
- Update status:
  - **"Qualified"**: Good opportunity, worth pursuing
  - **"Disqualified"**: Not a fit (wrong industry, no budget, competitor, etc.)

**Step 4: Conversion**
For qualified leads:
1. Click **"Convert to Hot Lead"** or **"Convert to Contact"**
2. System creates a Contact record with all details pre-filled
3. Lead moves out of External Leads list
4. You can now track it in Contacts/Hot Leads

**Lead Assignment:**
- Managers can assign leads to appropriate sales team members
- Click **"Assign"** icon
- Select user from dropdown
- Click **"Assign"**
- That user will receive notification and see the lead

**Lead Scoring (if enabled):**
- System may automatically score leads based on:
  - Company size
  - Industry match
  - Engagement level
  - Source quality
- Higher scores = higher priority

**Reporting:**
- Track lead sources: Which channels generate most leads?
- Conversion rates: What percentage of leads convert?
- Time to conversion: How long does lead nurturing take?
- Lead source ROI: Which campaigns are most effective?

**Tips for Marketing Management:**
- Process new leads within 24 hours
- Add detailed notes for sales team context
- Properly qualify before assigning to sales
- Track disqualification reasons to improve targeting
- Regularly review source performance

---

## Settings

### What is Settings?

Settings allow you to configure your personal preferences and (for Admins) system-wide configurations.

### Accessing Settings

1. Click **"Settings"** from the left menu
2. You'll see various configuration categories

### Personal Settings

**Profile Settings:**
- Update your display name
- Change profile picture
- Update mobile number
- Change password
- Set email signature

**Notification Preferences:**
- Email Notifications: Choose what events trigger emails
  - New contact assigned
  - Report reminders
  - Reminder/task notifications
  - Chat messages (when offline)
  - Deal updates

- Browser Notifications: Enable/disable
- Sound Alerts: On/Off
- Notification Frequency: Instant, Digest (hourly, daily)

**Display Preferences:**
- Language: Select your preferred language
- Date Format: DD/MM/YYYY or MM/DD/YYYY
- Time Format: 12-hour or 24-hour
- Timezone: Your working timezone
- Theme: Light or Dark mode (if available)

**Dashboard Preferences:**
- Choose which widgets to display
- Arrange dashboard layout
- Set default filters

### System Settings (Admin Only)

**Company Settings:**
- Company name and logo
- Address and contact information
- Business hours
- Fiscal year settings

**User Management Settings:**
- Default role for new users
- Password policy (length, complexity)
- Session timeout duration
- Maximum login attempts

**Email Configuration:**
- SMTP server settings
- Email templates
- Email signature template
- Automated email schedules

**Data Management:**
- Data backup schedule
- Data retention policies
- Export/import settings

**Integration Settings:**
- API keys
- Third-party integrations
- Webhook configurations

**Security Settings:**
- Two-factor authentication
- IP whitelist/blacklist
- Audit log settings
- Data encryption options

### Changing Your Password

1. Go to **Settings** → **"Profile Settings"**
2. Click **"Change Password"**
3. Enter:
   - Current Password
   - New Password (min 6 characters, letters + numbers)
   - Confirm New Password
4. Click **"Update Password"**
5. You'll be logged out and need to log in with new password

### Updating Notification Settings

1. Go to **Settings** → **"Notification Preferences"**
2. Check/uncheck boxes for events you want to be notified about
3. Choose delivery method: Email, Browser, Both, or None
4. Set frequency for digest emails if applicable
5. Click **"Save Preferences"**

---

## Reporting

### Overview

The Reporting module helps you track and document all your business activities and client interactions. There are two types of reports:

1. **Client Reporting**: Track activities with specific clients
2. **General Reporting**: Track your own daily work activities

---

### Client Reporting

#### Client Activity List

This is your starting point for client reporting.

**How to Access:**
1. Click **"Reporting"** in the left menu
2. Select **"Client Activity"**
3. You'll see a list of all contacts

**Understanding the List:**
- Shows all clients you can report on
- Displays: Company Name, Contact Name, Email, Mobile, City, RFQ Status
- Use search to find specific clients

#### Viewing Client Reports (Timeline View)

To see all reports for a specific client:

1. Find the client in Client Activity list
2. Click the **eye icon** (View Logs)
3. You'll see a comprehensive timeline view with:

   **Left Panel - Company & Contact Details:**
   - Company information
   - Contact person details
   - Contact owner information
   - Rating and status

   **Right Panel - Reporting Timeline:**
   - All reports displayed in chronological order
   - Each report shows:
     - Date (day, month, year in colored badge)
     - Work Type: Individual or Joint Work
     - Activity logs with icons (phone, email, meeting)
     - Timestamp of each activity
     - Description of what was done
     - Who reported it

4. **Two Tabs Available**:
   - **Reporting Logs**: Timeline of all reports
   - **Contact Association**: Shows transfer history, documents, and metadata

#### Creating a Client Report

**Method 1 - From Activity List:**
1. Go to Client Activity list
2. Find the client
3. Click the **plus icon** (Add Report)

**Method 2 - From Timeline View:**
1. Open the client's timeline view
2. Click the **blue floating (+) button** (bottom-right on mobile, top-right on desktop)

**Filling the Report Form:**

1. **Reporting Date** (Required): Select the date of activity
2. **Log Activity** (Required): Choose activity type:
   - Call
   - Email
   - Meeting
   - Follow-up
   - Demo/Presentation
   - Other

3. **Activity Outcome** (Required): Select based on activity type:
   - For Call: Answered, Busy, No Answer, etc.
   - For Email: Sent, Replied, Bounced, etc.
   - For Meeting: Completed, Scheduled, Cancelled, etc.

4. **RFQ Status** (Required): Update the client's status:
   - Lead
   - Qualified
   - Quotation Sent
   - Under Negotiation
   - Won
   - Lost

5. **Work Type** (Required): Choose one:
   - **Individual**: Solo work
   - **Join Work**: Collaboration with colleague
     - If Join Work selected, search and select the colleague's name

6. **Description** (Required): 
   - Write detailed notes about the interaction
   - Include key discussion points
   - Mention follow-up actions
   - Add any important observations

7. Click **"Submit"** to save the report
8. Click **"Cancel"** to discard

#### Editing Today's Reports

You can only edit reports created today:

1. Open the client's timeline
2. Find the log entry (must be today's date)
3. Click the **edit icon** (✏️)
4. Modify the description
5. Click **"Submit"** to save
6. Click **"Close"** to cancel

#### Deleting Reports

**Deleting a Single Log Entry:**
- Only possible for today's reports
- Only if the report has multiple log entries
- Click the **delete icon** (🗑️)
- Confirm deletion

**Deleting Entire Report:**
- Click the **delete icon** next to the work type badge
- Confirm deletion
- All associated logs will be deleted

#### Contact Association Tab

Shows additional contact information:

**Transfer History:**
- See if the contact was transferred between team members
- Shows who transferred, who received, and when
- Displays transfer reason

**Documents:**
- **Visiting Cards**: Uploaded business cards
- **KYC Documents**: Uploaded verification documents
- Click any document to view/download

**Contact Metadata:**
- Gender, Department, Lead Source
- Full address
- Social media profiles
- Created and updated timestamps

---

### General Reporting

General Reporting is for tracking your own daily work activities that are not client-specific.

#### Viewing Your General Reports

1. Click **"Reporting"** in the left menu
2. Select **"General Reporting"**
3. You'll see a timeline of your own work reports

**Timeline Shows:**
- Date badges (day, month, year)
- Work Type (Leave, Admin, Meeting, etc.)
- Detailed descriptions
- Timestamps
- Edit and delete options (for today's entries)

#### Creating a General Report

1. Click the **blue floating (+) button**
2. Fill in the form:

   **Reporting Date** (Required): Select date
   
   **Work Type** (Required): Choose from:
   - Leave
   - Admin (Administrative work)
   - Holiday
   - Strike
   - Training
   - Meeting
   - Other

   **Description** (Required): 
   - Describe what you did
   - Include details about meetings, training sessions, or tasks
   - Mention outcomes or decisions

3. Click **"Add"** to save
4. Click **"Cancel"** to discard

#### Editing General Reports

You can only edit today's reports:

1. Find the report in your timeline
2. Click the **edit icon** (✏️)
3. Modify the description
4. Click **"Submit"** to save
5. Click **"Close"** to cancel

#### Deleting General Reports

**Deleting a Log Entry:**
- Only for today's entries
- Only if report has multiple logs
- Click **delete icon** (🗑️)
- Confirm deletion

**Deleting Entire Report:**
- Available to Admin/Super Admin
- Click **delete icon** next to work type
- Confirm deletion

#### Pagination

- Reports are shown 4 per page
- Use page numbers at the bottom to navigate
- Click **Previous/Next** arrows to move between pages

---

## Tips & Best Practices

### General Tips

1. **Regular Updates**: Update reports daily while details are fresh
2. **Be Detailed**: Write comprehensive descriptions in reports
3. **Consistent Formatting**: Use similar structure in your notes
4. **Follow Up**: Note follow-up actions in report descriptions
5. **Status Updates**: Keep RFQ status current for accurate pipeline tracking

### Data Entry Best Practices

1. **Required Fields**: Always fill required fields marked with asterisk (*)
2. **Accurate Information**: Double-check phone numbers and emails
3. **Complete Profiles**: Add all available information for better tracking
4. **Consistent Naming**: Use standard formats for names and titles

### Reporting Best Practices

1. **Timely Reporting**: Create reports on the same day as the activity
2. **Specific Details**: Include names, amounts, dates mentioned in discussions
3. **Action Items**: Note any commitments made or next steps
4. **Outcome Recording**: Always select the appropriate activity outcome

### Search Tips

1. **Keywords**: Use specific words for better results
2. **Partial Match**: System finds results even with partial words
3. **Clear Filters**: Click X to clear search and see all records
4. **Case Insensitive**: Search works regardless of uppercase/lowercase

### Security Tips

1. **Strong Passwords**: Use mix of letters, numbers, and symbols
2. **Never Share**: Don't share your login credentials
3. **Lock Screen**: Lock your computer when away
4. **Logout**: Always logout when finished, especially on shared computers
5. **Update Password**: Change password periodically

### Performance Tips

1. **Stable Internet**: Use reliable internet connection
2. **Browser Updates**: Keep your browser updated
3. **Clear Cache**: Occasionally clear browser cache if app is slow
4. **One Tab**: Avoid opening multiple tabs of the same application

---

## Common Questions

### How do I know which contacts I'm responsible for?

Your assigned contacts are visible in the Map Users section. You can also see "Contact Owner" information when viewing contact details.

### Can I edit old reports?

No, you can only edit reports created today. This maintains data integrity and accurate historical records.

### What's the difference between Individual and Join Work?

- **Individual**: Activities you perform alone
- **Join Work**: Activities done in collaboration with a colleague (e.g., joint client meetings)

### Why can't I delete a log entry?

You can only delete:
- Today's log entries
- When the report has more than one log entry (at least one must remain)
- If you have appropriate permissions

### How do I export data?

Contact your system administrator for data export options and reports.

### What if I forget my password?

Use the "Forgot Password?" link on the login page to receive a password reset email.

### Who do I contact for support?

Contact your system administrator or IT support team for:
- Technical issues
- Access problems
- Feature requests
- Training needs

---

## Quick Reference: Common Actions

| Action | Location | Button/Icon |
|--------|----------|-------------|
| Add Company | Companies page | + New Company |
| Add Contact | Contacts page | + New Contact |
| Add Hot Lead | Hot Leads page | + Add Lead |
| Convert Lead | Hot Leads page | Convert button |
| Create Deal | Deals page | + New Deal |
| Update Deal Stage | Deals page | Edit icon ✏️ |
| Create Reminder | Reminders page | + New Reminder |
| Mark Task Done | Reminders page | Checkbox ✓ |
| Assign Contacts | Map User page | Click on user name |
| Create Client Report | Client Activity | + icon (blue) |
| View Client Timeline | Client Activity | Eye icon 👁️ |
| Create General Report | General Reporting | + button (blue) |
| View My Report | My Report page | Select date range |
| View Team Report | Team Report page | Select team member |
| Run BI Report | BI Reports | Select report type |
| Send Chat Message | Chat page | Type and press Enter |
| Process External Lead | Marketing Mgmt | Click on lead |
| Edit Entry | Any list | Edit icon ✏️ |
| View Details | Any list | Eye icon 👁️ |
| Delete Entry | Any list | Delete icon 🗑️ |
| Search | Any list | Search box at top |
| Logout | Top-right corner | Profile > Sign Out |

---

## Keyboard Shortcuts

- **Tab**: Move to next field in forms
- **Shift + Tab**: Move to previous field
- **Enter**: Submit form (when in input field)
- **Escape**: Close dialog/modal

---

## Need Help?

If you encounter any issues or need assistance:

1. **Check this guide** for instructions
2. **Contact your team lead** for process questions
3. **Contact IT support** for technical issues
4. **System Administrator** for access and permissions

---

**Document Version**: 2.0  
**Last Updated**: January 2025  
**Application**: LogisticsCRM  
**Coverage**: Complete application features including all 18 modules

---

*Thank you for using LogisticsCRM! We hope this guide helps you work more efficiently and manage your client relationships effectively.*
