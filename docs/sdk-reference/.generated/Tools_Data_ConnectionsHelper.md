**`ConnectionsHelper`** — `WebCon.WorkFlow.SDK.Tools.Data`

Helper class for connections

- `Task<String> GetConnectionStringToDatabaseAsync(GetByDataSourceParams args)` *(method)* — Method that extracts connection string from sql data source.
- `ExchangeConnection GetConnectionToExchange(GetByConnectionParams args)` *(method)* — Method that extracts connection information from an Exchange connection.
- `SharePointConnection GetConnectionToSP(GetByDataSourceParams args)` *(method)* — Method that extracts connection string from SharePoint data source.
- `SharePointListConnection GetConnectionToSPList(GetByDataSourceParams args)` *(method)* — Method that extracts connection string from Sp list data source.
- `WebServiceConnection GetConnectionToWebService(GetByDataSourceParams args)` *(method)* — Method that extracts connection string from Web service data source.
- `IWebProxy GetProxy(String url)` *(method)* — Method that extracts proxy connection from system for an url passed.
- `Task<HttpClient> GetRestConnectionClientAsync(GetByConnectionParams args)` *(method)* — Method that returns an authorized client for a REST connection.
