 # Database Schema

### Proposal for Database Schema

#### Introduction

This proposal outlines the database schema for the systems described in the user stories. The schema is designed to support the property acquisition management system, community engagement platform, sustainability monitoring tool, investor relations portal, and ethical investment compliance system. The schema aims to ensure data integrity, facilitate efficient data retrieval, and support scalability for future enhancements.

#### Database Design Principles

1. **Normalization**: Ensure data is logically stored and redundancy is minimized.
2. **Referential Integrity**: Use foreign key constraints to maintain data consistency.
3. **Scalability**: Design the schema to accommodate growth in data volume.
4. **Security**: Implement appropriate access controls and encryption to protect sensitive data.
5. **Performance**: Optimize for query performance and efficient data retrieval.

#### Proposed Database Schema

##### 1\. Property Acquisition Management System

**Tables**:

1. **Properties**
    
    - `PropertyID` (Primary Key)
    - `Location`
    - `Price`
    - `SellerID` (Foreign Key referencing Sellers)
    - `Status`
    - `CreatedDate`
    - `UpdatedDate`
2. **Sellers**
    
    - `SellerID` (Primary Key)
    - `Name`
    - `ContactInfo`
    - `Address`
3. **Documents**
    
    - `DocumentID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `DocumentType`
    - `FilePath`
    - `UploadedDate`
4. \*\*DealStatus\`
    
    - `StatusID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `Status`
    - `Date`
5. **Users**
    
    - `UserID` (Primary Key)
    - `Username`
    - `PasswordHash`
    - `Role`
    - `CreatedDate`
6. **PropertyUsers**
    
    - `PropertyUserID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `UserID` (Foreign Key referencing Users)
    - `Role`

##### 2\. Community Engagement Platform

**Tables**:

1. **Residents**
    
    - `ResidentID` (Primary Key)
    - `Name`
    - `Email`
    - `Address`
    - `CreatedDate`
2. **Posts**
    
    - `PostID` (Primary Key)
    - `ResidentID` (Foreign Key referencing Residents)
    - `Title`
    - `Content`
    - `PostDate`
3. **Events**
    
    - `EventID` (Primary Key)
    - `Title`
    - `Description`
    - `EventDate`
    - `Location`
4. **Feedback**
    
    - `FeedbackID` (Primary Key)
    - `ResidentID` (Foreign Key referencing Residents)
    - `Content`
    - `SubmittedDate`
5. **Forums**
    
    - `ForumID` (Primary Key)
    - `Title`
    - `Description`
6. **ForumPosts**
    
    - `ForumPostID` (Primary Key)
    - `ForumID` (Foreign Key referencing Forums)
    - `ResidentID` (Foreign Key referencing Residents)
    - `Content`
    - `PostDate`

##### 3\. Sustainability Monitoring Tool

**Tables**:

1. **Properties** (Shared with Property Acquisition Management System)
    
    - `PropertyID` (Primary Key)
    - `Location`
    - `Price`
    - `SellerID`
    - `Status`
2. **Metrics**
    
    - `MetricID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `MetricType`
    - `Value`
    - `RecordedDate`
3. **Goals**
    
    - `GoalID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `MetricType`
    - `TargetValue`
    - `DueDate`
4. **Reports**
    
    - `ReportID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `ReportType`
    - `GeneratedDate`
    - `FilePath`

##### 4\. Investor Relations Portal

**Tables**:

1. **Investors**
    
    - `InvestorID` (Primary Key)
    - `Name`
    - `Email`
    - `ContactInfo`
    - `CreatedDate`
2. **Investments**
    
    - `InvestmentID` (Primary Key)
    - `InvestorID` (Foreign Key referencing Investors)
    - `PropertyID` (Foreign Key referencing Properties)
    - `Amount`
    - `InvestmentDate`
3. \*\*Portfolio\`
    
    - `PortfolioID` (Primary Key)
    - `InvestorID` (Foreign Key referencing Investors)
    - `PropertyID` (Foreign Key referencing Properties)
    - `Value`
    - `LastUpdated`
4. **Messages**
    
    - `MessageID` (Primary Key)
    - `InvestorID` (Foreign Key referencing Investors)
    - `SenderID` (Foreign Key referencing Users)
    - `Content`
    - `SentDate`
5. **Documents** (Shared with Property Acquisition Management System)
    
    - `DocumentID` (Primary Key)
    - `PropertyID`
    - `DocumentType`
    - `FilePath`
    - `UploadedDate`

##### 5\. Ethical Investment Compliance System

**Tables**:

1. **ComplianceCriteria**
    
    - `CriteriaID` (Primary Key)
    - `Description`
    - `Category`
    - `CreatedDate`
2. **PropertyCompliance**
    
    - `PropertyComplianceID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `CriteriaID` (Foreign Key referencing ComplianceCriteria)
    - `Status`
    - `DateChecked`
    - `Notes`
3. **ComplianceReports**
    
    - `ComplianceReportID` (Primary Key)
    - `PropertyID` (Foreign Key referencing Properties)
    - `ReportDate`
    - `Summary`
    - `FilePath`

#### Security and Access Control

1. **Roles and Permissions**
    
    - Define roles (Admin, Manager, Officer, Resident, Investor) and assign appropriate permissions.
    - Implement role-based access control (RBAC) to restrict access to sensitive data.
2. **Encryption**
    
    - Encrypt sensitive data at rest and in transit.
    - Use secure hashing algorithms for passwords.
3. **Audit Logs**
    
    - Maintain logs for all data access and modification activities.
    - Regularly review audit logs for suspicious activities.

#### Scalability Considerations

1. **Partitioning**
    
    - Partition large tables based on criteria such as property location or date.
    - Implement horizontal scaling strategies where appropriate.
2. **Indexing**
    
    - Create indexes on frequently queried columns to improve query performance.
    - Regularly monitor and optimize indexes.
3. **Replication**
    
    - Implement database replication for load balancing and high availability.
    - Ensure data consistency across replicated instances.

#### Conclusion

This proposed database schema is designed to support Realty Roots' mission of ethical investment and community engagement. It ensures data integrity, security, and scalability while providing the necessary functionality for efficient property acquisition management, community engagement, sustainability monitoring, investor relations, and ethical compliance.

Feedback from stakeholders and further refinement during the implementation phase will ensure that the final schema meets all business requirements effectively.