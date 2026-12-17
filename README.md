# eMission
 
An ASP.NET Core Web API that estimates the carbon emissions from electricity use. It can also pull a household's real hourly consumption from their energy supplier and chart it.
 
It takes electricity figures (entered by hand, or fetched from the [Octopus Energy API](https://developer.octopus.energy/rest/)), converts them into estimated CO₂ emissions using the [Carbon Interface API](https://www.carboninterface.com/), and returns the results as JSON or as a ready-made graph image.
 
> **Disclaimer:** the estimates use national grid averages. They don't reflect the actual emissions of any tariff, including renewable tariffs. See [Octopus Energy's renewables page](https://octopus.energy/renewables/) for more.
 
## Features
 
- **Emissions estimate:** send an electricity value (kWh or MWh) and a two-letter country code, and get back the estimated CO₂ emissions in grams, with a timestamp.
- **Supplier consumption data:** Octopus Energy customers can fetch their hourly consumption for the last *n* days using their API key, MPAN and meter serial number.
- **Hourly emissions:** hourly consumption converted into estimated hourly CO₂ emissions using the GB grid emission factor.
- **Graphs:** hourly consumption and hourly emissions plotted as JPEG charts with [ScottPlot](https://scottplot.net/).
- **Pluggable suppliers:** each energy supplier is a self-contained plugin, found at startup by reflection, so new suppliers can be added without changing the core API.
- **Validation and documentation:** custom validation attributes (enum values, ISO country codes, required and positive values), with XML doc comments surfaced in Swagger UI.
 
## Tech stack
 
| Area | Technology |
| --- | --- |
| Framework | .NET 8, ASP.NET Core Web API |
| API docs | Swagger / OpenAPI (Swashbuckle) with XML comments |
| HTTP | `IHttpClientFactory` named clients |
| Charts | ScottPlot 5 |
| JSON | System.Text.Json, Newtonsoft.Json |
| External APIs | Carbon Interface, Octopus Energy |
 
## Architecture
 
The solution is split into layers in a Clean Architecture style:
 
```
eMissionWebApi/            EMission.Api: controllers, DTOs, validators, plugin discovery, DI setup
EMission.Application/      Services, interfaces, application models, graph plotting
EMIssion.Infrastructure/   External API clients and response mapping
EMission.Domain/           Enums, entities, ISO country code data
```
 
- **Dependency inversion:** the Application layer defines the interfaces (`IEmissionsEstimateApiClient`, `IElectricityConsumptionApiClient`), and Infrastructure implements them. Services never depend on a concrete HTTP client.
- **Plugin system:** `PluginConfigurer` scans the API assembly at startup for types implementing `IPlugin` and calls `ConfigureServices` on each one to register its services. `OctopusPlugin` is the reference implementation.
- **Error handling:** external API failures (timeouts, cancellations, HTTP errors, unexpected responses) are wrapped in specific exceptions such as `ElectricityEmissionsApiClientException`.
 
## API endpoints
 
| Method | Route | Description | Returns |
| --- | --- | --- | --- |
| `POST` | `/api/ElectricityEmissions` | Emissions estimate for a given amount of electricity | JSON |
| `POST` | `/api/octopus/consumption` | Hourly consumption (kWh) for an Octopus meter | JSON |
| `POST` | `/api/octopus/emissions` | Estimated hourly CO₂ emissions (g) | JSON |
| `POST` | `/api/octopus/consumption-graph` | Hourly consumption chart | `image/jpeg` |
| `POST` | `/api/octopus/emissions-graph` | Hourly emissions chart | `image/jpeg` |
 
### Example: emissions estimate
 
```http
POST /api/ElectricityEmissions
Content-Type: application/json
 
{
  "electricalUnits": "KWh",
  "electricityValue": 42.5,
  "countryCode": "gb"
}
```
 
### Example: Octopus request body
 
```json
{
  "apiKey": "<your Octopus API key>",
  "mpan": "<your meter point number>",
  "serialNumber": "<your meter serial number>",
  "days": 7
}
```
 
Octopus customers can find their API key, MPAN and meter serial number on the [developer dashboard](https://octopus.energy/dashboard/new/accounts/personal-details/api-access).
 
## Getting started
 
### Prerequisites
 
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- A free [Carbon Interface API key](https://www.carboninterface.com/)
- Optional: an Octopus Energy account, for the `/api/octopus` endpoints
 
### Run locally
 
```bash
git clone https://github.com/DrBenSullivan/eMission.git
cd eMission/eMissionWebApi
 
# Store your Carbon Interface API key with .NET user secrets (never commit it)
dotnet user-secrets set "CarbonInterfaceApiKey" "<your-api-key>"
 
dotnet run --launch-profile https
```
 
Then open **https://localhost:7054/swagger** to try the endpoints in Swagger UI.
 
`CarbonInterfaceApiBaseUri` is already set in `appsettings.json`. The app won't start if either setting is missing.
 
## Adding another energy supplier
 
1. Add an interface and API client for the supplier under `EMIssion.Infrastructure/Plugins/<Supplier>`.
2. Add a service under `EMission.Application/Plugins/<Supplier>` that uses `IElectricityEmissionsEstimateService` for the emission factor.
3. Add a controller and DTOs under `eMissionWebApi/Plugins/<Supplier>`, implementing `IElectricityController<TRequestDto>`.
4. Add a class implementing `IPlugin` that registers the new services. `PluginConfigurer` picks it up automatically at startup.
 
## Roadmap
 
- Unit and integration tests
- Global exception handling with ProblemDetails responses
- Support for more energy suppliers
- Containerisation with Docker
 
## Author
 
**Ben Sullivan**: [GitHub](https://github.com/DrBenSullivan) · [LinkedIn](https://www.linkedin.com/in/drbensullivan)
 
Built in October 2024 as a learning project in API design, external API integration and extensible architecture.
 
