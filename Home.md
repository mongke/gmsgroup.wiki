Main Flow: Reconciliation Process

1. **Start: "Create"**
   - Action: Trigger to create a new reconciliation document.
   - Description: This step initiates the process of creating a reconciliation document.

2. **Data Fields:**
   - **Date**: [Field for entering the date]  
   - **Distance**: [Field for entering the distance]  
   - **Check Number**: [Field for entering the check number]  
   - **Amount**: [Field for entering the amount]  
   - **Type**: [Field for specifying the type]  
   - **Status**: [Field to capture the status of the document, e.g., Pending, Completed]  
   
3. **Process Stages (Flow):**
   - **Checking Stage 1**
     - **Action**: Validate the first set of data.
     - **Fields Involved**: Date, Amount, Type  
     - **Description**: The data entered is validated to check if it matches the required criteria. If there are discrepancies, the process returns for correction.

   - **Checking Stage 2**
     - **Action**: Cross-check data for consistency.
     - **Fields Involved**: Check Number, Amount  
     - **Description**: This stage cross-verifies the check number and amount fields to ensure data is accurate. If issues are found, corrections are prompted.

   - **Checking Stage 3**
     - **Action**: Final validation before creating the document.
     - **Fields Involved**: All Data Fields (Date, Amount, Check Number, Type, Status)
     - **Description**: A final check of all fields is done to ensure that everything is in order before proceeding with document creation. If valid, it moves to the next step; otherwise, the process is halted for correction.

4. **Reconciliation Document:**
   - **Document Date**: [Date on which the reconciliation document is created]
   - **Total Amount**: [Final amount after reconciliation]
   - **Document Status**: [Status of reconciliation, e.g., Completed, Pending]
   
5. **Action Buttons:**
   - **Create Document**: This action finalizes the reconciliation and generates the reconciliation document.
   - **Cancel**: Option to discard the process and reset all data.
   - **Edit**: Option to make corrections to any part of the data before proceeding.

6. **End**
   - Once the document is created, it moves to the "completed" status, and any further actions can be performed like saving the document, exporting, or closing the process.

7. **Additional Features:**
   - Option to view previous reconciliation documents.
   - Option to update any earlier documents if discrepancies are found.
   - Option to export data in a structured report (e.g., PDF, CSV).

Flow Example:

- **Step 1**: Create -> Enter Date, Amount, Check Number, and Type.
- **Step 2**: Validate the entered data in "Checking Stage 1".
- **Step 3**: Cross-check for consistency in "Checking Stage 2".
- **Step 4**: Final validation in "Checking Stage 3".
- **Step 5**: Document is created, status is set, and action buttons appear for further steps.



```mermaid
flowchart TD
    A[Create] --> B[Data Fields]
    B --> C[Date]
    B --> D[Distance]
    B --> E[Check Number]
    B --> F[Amount]
    B --> G[Type]
    B --> H[Status]
    
    A --> I[Reconciliation Document]
    I --> J[Date]
    I --> K[Amount]
    I --> L[Status]
    
    A --> M[Process Stages]
    M --> N[Checking Stage 1]
    N --> O[Validate: Date, Amount, Type]
    
    M --> P[Checking Stage 2]
    P --> Q[Cross-check: Check Number, Amount]
    
    M --> R[Checking Stage 3]
    R --> S[Final Validation: All Data Fields]
    
    A --> T[Action Buttons]
    T --> U[Create Document]
    T --> V[Cancel]
    T --> W[Edit]
    
    A --> X[End]
    
    subgraph ReconciliationDocumentDetails [Reconciliation Document Details]
        J
        K
        L
    end
    
    subgraph ProcessStages [Process Stages]
        N
        P
        R
    end
    
    subgraph ActionButtons [Action Buttons]
        U
        V
        W
    end


