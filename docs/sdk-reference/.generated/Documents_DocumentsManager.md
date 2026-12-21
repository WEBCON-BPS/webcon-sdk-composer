**`DocumentsManager`** — `WebCon.WorkFlow.SDK.Documents`

Utility class for managing document instances

- `Task DeleteDocumentAsync(Int64 documentID)` *(method)* — Deletes workflow element.
- `Task DeleteDocumentWithAdminPrivilegesAsync(Int64 documentID)` *(method)* — Deletes workflow element without checking the current user's permissions.
- `Task<ExistingDocumentData> GetDocumentByIdAsync(Int64 documentID)` *(method)* — Getting existing workflow element
- `Task<ExistingDocumentData> GetDocumentByIdWithAdminPrivilegesAsync(Int64 documentID)` *(method)* — Getting existing workflow element without checking the current user's permissions
- `Task<ExistingDocumentData> GetDocumentByInstanceNumberAsync(String instanceNumber)` *(method)* — Getting existing workflow element
- `Task<ExistingDocumentData> GetDocumentByInstanceNumberWithAdminPrivilegesAsync(String instanceNumber)` *(method)* — Getting existing workflow element without checking the current user's permissions
- `Task<NewDocumentData> GetNewDocumentAsync(GetNewDocumentParams args)` *(method)* — Getting new workflow element to start new workflow.
- `Task<MoveDocumentToNextStepResult> MoveDocumentToNextStepAsync(MoveDocumentToNextStepParams args)` *(method)* — Method that moves given workflow element to next step
- `Task<StartNewWorkFlowResult> StartNewWorkFlowAsync(StartNewWorkFlowParams args)` *(method)* — Start of new workflow
- `Task<ValueTuple<Boolean, ExistingDocumentData>> TryGetDocumentByIdAsync(Int64 documentID)` *(method)* — Try to get a existing workflow element
- `Task<ValueTuple<Boolean, ExistingDocumentData>> TryGetDocumentByIdWithAdminPrivilegesAsync(Int64 documentID)` *(method)* — Try to get a existing workflow element without checking the current user's permissions
- `Task<ValueTuple<Boolean, ExistingDocumentData>> TryGetDocumentByInstanceNumberAsync(String instanceNumber)` *(method)* — Try to get a existing workflow element
- `Task<ValueTuple<Boolean, ExistingDocumentData>> TryGetDocumentByInstanceNumberWithAdminPrivilegesAsync(String instanceNumber)` *(method)* — Try to get a existing workflow element without checking the current user's permissions
- `Task UpdateDocumentAsync(UpdateDocumentParams args)` *(method)* — Workflow element update without moving to next step.
