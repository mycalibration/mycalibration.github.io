![KELLER myCalibration Logo](./media/MyCalibration_transp.png "logo")  
  
Table of Contents  
=================  
  
   [1) Overview](#1-overview)  
   [2) Web App](#2-web-app)  
   [3) Web API](#3-web-api)  
   [4) The JSON Schema](#4-the-json-schema)  
   [5) Sample Software](#5-sample-software)  
   [6) FAQ](#6-faq)  
   [7) Roadmap](#7-roadmap)  
   [8) Release Notes](#8-release-notes)  
  
---  
  
## 1) Overview  
  
KELLER's «myCalibration» is a data platform for KELLER customers. It gives customers access to the digital calibration data of their KELLER sensors.  
  
### Cloud Data Retention Period  
  
Data is available to customers in myCalibration for **24 months**. *(The original measurement data is stored at KELLER for a minimum of 10 years.)*  
  
### Data  
  
![Web App UI](./media/json-example.jpg)  
  
#### Contents  
  
«myCalibration» is designed to handle data from various KELLER transducers and transmitters. For example, it can store information from mathematical compensation models as well as X-line transmitter calibration data.  
  
#### Format  
  
Calibration data is available in JSON format. Its widespread use and the broad availability of programming libraries allow easy and quick integration into customer software. JSON data can also be inspected in any text editor.  
  
#### Structure  
  
The structure of each JSON file is defined by a JSON schema. The schema is publicly available, enabling full integration into customer software.  
  
### Access  
  
#### Web App  
  
A user interface accessible through any standard web browser gives customers access to their sensor calibration data. Customer data is accessible only after an individual login and cannot be viewed by other customers.  
Using the available search and filter functions, a user can download the calibration data of individually selected sensors or perform a bulk download of multiple datasets.  
  
#### Web API  
  
A REST API is available for automated access. Customers can integrate it into their processes—for example, to automatically download calibration data for newly received sensors and incorporate it into their production workflows.  
  
---  
  
## 2) Web App  
  
The web app is here: [https://mycalibration.azurewebsites.net/](https://mycalibration.azurewebsites.net)  
  
![Web App UI](./media/web-app-example.png?raw=true)  
  
There is a free demo account with the username '*Demo1234*' and password '*Demo1234*'.  
  
### Sign Up & Sign In  
  
To create an account, select **Sign Up** and follow the instructions. A *username*, an *email address*, and acceptance of the **Terms and Conditions** are required.  
  
To test myCalibration without creating an account, use the free demo account '**Demo1234**' with the password '**Demo1234**' to view the demo data.  
  
![login example](./media/login-demo1234.png?raw=true)  
  
---  
  
## 3) Web API  
  
The Web API URL is [https://mycalibrationapi.azurewebsites.net](https://mycalibrationapi.azurewebsites.net).  
  
The OpenAPI specification is available at [https://mycalibrationapi.azurewebsites.net/swagger/index.html](https://mycalibrationapi.azurewebsites.net/swagger/index.html).  
  
Calibration data can be exported as:  
  
- JSON metadata (header only)  
- a ZIP file containing the filtered and compressed JSON files (header and data)  
  
The Swagger JSON file is available at [https://mycalibrationapi.azurewebsites.net/swagger/v1/swagger.json](https://mycalibrationapi.azurewebsites.net/swagger/v1/swagger.json).  
  
### Most important API endpoints  
  
#### GET /v1/CalibrationData/Headers  
  
Returns metadata (the header portion) for the accessible calibration data. See [Header data](#mefistoviewmodel).  
  
| Name | Located in | Description | Required | Schema |  
| ---- | ---------- | ----------- | -------- | ---- |  
| skip | query | Optional. Skips the specified number of rows. The opposite of `take`. | No | integer |  
| take | query | Optional. Returns only the specified number of metadata rows. The opposite of `skip`. If omitted, the API attempts to return all rows. | No | integer |  
  
#### GET /v1/CalibrationData  
  
Returns the complete calibration data in JSON format. The query can be filtered with the available [filter parameters](#filter-parameters).  
  
#### GET /v1/CalibrationData/Export  
  
Exports the filtered calibration data as a ZIP (or Brotli) archive containing the JSON calibration files. The response contains a download link. *Brotli files are currently not supported.*  
  
| Name | Located in | Description | Required | Schema |  
| ---- | ---------- | ----------- | -------- | ---- |  
| fileType | query | `1` = Merge all calibration data items into one JSON list.<br />`2` = Merge all items into one JSON list and compress that file as ZIP.<br />`3` = Store each item as a JSON file and compress all files into one ZIP archive.<br />`4` = Store each item as a JSON file and compress all files into one Brotli archive. | No | ExportFileType |  
  
In addition, this endpoint accepts all [filter parameters](#filter-parameters).  
  
#### GET /v1/CalibrationData/Count  
  
Returns the number of calibration datasets that match the optional search parameters. See [filter/search parameters](#filter-parameters).  
If the search parameter or its fields are `null`, the result is the number of all sensors accessible to the account.  
Use this endpoint to determine how many files a query will return.  
  
#### GET /v1/CalibrationData/List  
  
Returns a list of the identifier strings for the calibration datasets that match the optional search parameters. See [filter/search parameters](#filter-parameters).  
These identifier strings (***IncludedIds***) can then be used as a filter parameter in ***GET /v1/CalibrationData***.  
  
#### GET /v1/CalibrationData/New  
  
Returns a list of all data stored in myCalibration after the given ***since*** date and time. Data is usually stored approximately one day before shipment from Switzerland. This is related to, but often differs from, the dispatch date.  
  
| Name | Located in | Description | Required | Schema |  
| ---- | ---------- | ----------- | -------- | ---- |  
| since | query | UTC date and time; the response contains all data added after this moment. | Yes | string (date-time) |  
  
#### PUT /v1/CalibrationData/New  
  
**WARNING:** Use this endpoint only if you understand its behavior. For guidance, contact <engineering@keller-pressure.com>.  
It returns all new data—calibration data that has not previously been requested through this endpoint. A second request may therefore return an empty list.  
If necessary, `countOfHoursDataWasAlreadyRequested` can return data requested again within the specified number of hours.  
The `countOfHoursDataWasAlreadyAssigned` parameter is also optional.  
  
| Name | Located in | Description | Required | Schema |  
| ---- | ---------- | ----------- | -------- | ---- |  
| take | query |  | No | integer |  
| countOfHoursDataWasAlreadyRequested | query |  | No | integer |  
| countOfHoursDataWasAlreadyAssigned | query |  | No | integer |  
  
### MefistoViewModel  
  
Mefisto stands for **ME**tainfo for **FI**le **STO**rage.  
Example:  
  
```  
{  
  "id": 28651,  
  "customerName": "DemoData Inc.",  
  "customerNumber": 12345678,  
  "subCustomerNumber": 0,  
  "remarks": "",  
  "serialNumber": "23650",  
  "productNumber": "123856.1113",  
  "productType": "PA-23R",  
  "pressureType": "Pa",  
  "productSeries": "23R",  
  "compensatedTemperatureRangeMin": 15.0,  
  "compensatedTemperatureRangeMax": 70.0,  
  "compensatedTemperatureRangeUnit": "C",  
  "compensatedPressureRangeMin": 0.0,  
  "compensatedPressureRangeMax": 1.0,  
  "compensatedPressureRangeUnit": "Bar",  
  "electricSupplyMin": 4.5,  
  "electricSupplyMax": 24.0,  
  "electricSupplyMagnitude": 0.0,  
  "electricSupplyUnit": "V",  
  "orderNumber": 9990740,  
  "orderPosition": 1,  
  "orderTargetDispatchDate": "2017-05-26T00:00:00",  
  "customerOrderNumber": "Cust-9990740-123",  
  "customerReferenceNumber": "ABC",  
  "customerProductType": "123451-1113",  
  "subCustomerOrderNumber": null,  
  "subCustomerOrderPosition": null,  
  "assignedToSubCustomerDateUtc": null  
}  
```  
  
| Name | Type | Description |  
| ---- | ---- | ----------- |  
| Id | Integer | Internal ID |  
| CustomerName | String | Customer name |  
| CustomerNumber | Integer | KELLER customer identification number |  
| SubCustomerNumber | Integer | KELLER customer identification number for a subcustomer |  
| Remarks | String | Optional remarks or notes |  
| SerialNumber | String | KELLER product serial number |  
| ProductNumber | String | KELLER product number |  
| ProductType | String | KELLER product type |  
| PressureType | String | KELLER product pressure type |  
| ProductSeries | String | KELLER product series |  
| CompensatedTemperatureRangeMin | Double | Minimum of the compensated temperature range |  
| CompensatedTemperatureRangeMax | Double | Maximum of the compensated temperature range |  
| CompensatedTemperatureRangeUnit | String | Unit of the compensated temperature range |  
| CompensatedPressureRangeMin | Double | Minimum of the compensated pressure range |  
| CompensatedPressureRangeMax | Double | Maximum of the compensated pressure range |  
| CompensatedPressureRangeUnit | String | Unit of the compensated pressure range |  
| ElectricSupplyMin | Double | Minimum nominal electric supply |  
| ElectricSupplyMax | Double | Maximum nominal electric supply |  
| ElectricSupplyMagnitude | Double | Nominal electric supply magnitude |  
| ElectricSupplyUnit | String | Nominal electric supply unit |  
| OrderNumber | Integer | KELLER purchase order number |  
| OrderPosition | Integer | KELLER purchase order position |  
| OrderTargetDispatchDate | Date | Target dispatch date of the order |  
| CustomerOrderNumber | String | Customer's internal purchase order number |  
| CustomerReferenceNumber | String | Customer's internal reference number |  
| CustomerProductType | String | Customer's internal product type |  
| SubCustomerOrderNumber | String | Invoice number supplied by the customer for the subcustomer |  
| SubCustomerOrderPosition | String | Additional order details supplied by the customer, e.g., an invoice line |  
| AssignedToSubCustomerDateUtc | Date | UTC date and time when the data was assigned to a subcustomer |  
  
### Filter parameters  
  
| Name | Located in | Description | Required | Schema  |  
| ---- | ---------- | ----------- | -------- | ------- |  
| IncludedIds | query | If `null`, all items are selected unless individual IDs are excluded with `ExcludedIds`. If not `null`, only the listed IDs are selected.<br />`IncludedIds` and `ExcludedIds` cannot both contain values; at least one must be `null`.<br />The list is limited to 50 IDs. | No | [ string ] |  
| ExcludedIds | query | If not `null`, all items except the listed IDs are selected.<br />`IncludedIds` and `ExcludedIds` cannot both contain values; at least one must be `null`.<br />The list is limited to 50 IDs. | No | [ string ] |  
| OrderNumbers | query | List of order numbers | No | [ string ] |  
| OrderPositions | query | List of order positions | No | [ string ] |  
| DateFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, or `inRange`.<br />`DateTo` is required for `inRange`.<br />Example: `DateFilterType=greaterThan&Date=2021-08-01` returns data newer than August 1, 2021. | No | string |  
| Date | query | Dispatch date in `yyyy-MM-dd` format, e.g., `2021-12-24`.<br />Normally this list contains one value. To request multiple exact dates, use `DateFilterType=equals` and omit `DateTo`. | No | [ string ] |  
| DateTo | query | End date for `DateFilterType=inRange`, in `yyyy-MM-dd` format. | No | string |  
| CustomerProductTypes | query | Use `blank` to search for blank values. | No | [ string ] |  
| PressureTypes | query | E.g., `["pa","paa","pr"]`. See [PressureTypes](#pressuretypes) for the supported API strings. | No | [ string ] |  
| ProductSeries | query | E.g., `["10LHP","25Y","46X","K-102"]` | No | [ string ] |  
| ProductNumbers | query |  | No | [ string ] |  
| SerialNumberSearchText | query | Finds serial numbers containing this text. | No | string |  
| PressureMinFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, `inRange`, `lessThanOrEqual`, or `greaterThanOrEqual`.<br />`PressureMinTo` is required for `inRange`. | No | string |  
| PressureMin | query | Lower pressure bound or value to compare with the minimum pressure. | No | double |  
| PressureMinTo | query | Upper bound of the minimum-pressure range.<br />Used when `PressureMinFilterType` is `inRange`. | No | double |  
| PressureMaxFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, `inRange`, `lessThanOrEqual`, or `greaterThanOrEqual`.<br />`PressureMaxTo` is required for `inRange`. | No | string |  
| PressureMax | query | Lower pressure bound or value to compare with the maximum pressure. | No | double |  
| PressureMaxTo | query | Upper bound of the maximum-pressure range.<br />Used when `PressureMaxFilterType` is `inRange`. | No | double |  
| PressureUnit | query | List of pressure units | No | [ string ] |  
| TemperatureMinFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, `inRange`, `lessThanOrEqual`, or `greaterThanOrEqual`.<br />`TemperatureMinTo` is required for `inRange`. | No | string |  
| TemperatureMin | query | Lower temperature bound or value to compare with the minimum temperature. | No | double |  
| TemperatureMinTo | query | Upper bound of the minimum-temperature range.<br />Used when `TemperatureMinFilterType` is `inRange`. | No | double |  
| TemperatureMaxFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, `inRange`, `lessThanOrEqual`, or `greaterThanOrEqual`.<br />`TemperatureMaxTo` is required for `inRange`. | No | string |  
| TemperatureMax | query | Lower temperature bound or value to compare with the maximum temperature. | No | double |  
| TemperatureMaxTo | query | Upper bound of the maximum-temperature range.<br />Used when `TemperatureMaxFilterType` is `inRange`. | No | double |  
| TemperatureUnit | query | List of temperature units | No | [ string ] |  
| SupplyMinFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, `inRange`, `lessThanOrEqual`, or `greaterThanOrEqual`.<br />`SupplyMinTo` is required for `inRange`. Either min/max or magnitude is used. | No | string |  
| SupplyMin | query | Lower supply bound or value to compare with the minimum supply. Either min/max or magnitude is used. | No | double |  
| SupplyMinTo | query | Upper bound of the minimum-supply range.<br />Used when `SupplyMinFilterType` is `inRange`. Either min/max or magnitude is used. | No | double |  
| SupplyMaxFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, `inRange`, `lessThanOrEqual`, or `greaterThanOrEqual`.<br />`SupplyMaxTo` is required for `inRange`. Either min/max or magnitude is used. | No | string |  
| SupplyMax | query | Lower supply bound or value to compare with the maximum supply. Either min/max or magnitude is used. | No | double |  
| SupplyMaxTo | query | Upper bound of the maximum-supply range.<br />Used when `SupplyMaxFilterType` is `inRange`. Either min/max or magnitude is used. | No | double |  
| SupplyMagnitudeFilterType | query | One of `equals`, `greaterThan`, `lessThan`, `notEqual`, `inRange`, `lessThanOrEqual`, or `greaterThanOrEqual`.<br />`SupplyMagnitudeTo` is required for `inRange`. Either min/max or magnitude is used. | No | string |  
| SupplyMagnitude | query | Lower supply bound or value to compare with the supply magnitude. Either min/max or magnitude is used. | No | double |  
| SupplyMagnitudeTo | query | Upper bound of the supply-magnitude range.<br />Used when `SupplyMagnitudeFilterType` is `inRange`. Either min/max or magnitude is used. | No | double |  
| SupplyUnit | query | List of supply units | No | [ string ] |  
| CustomerReferenceNumberSearchText | query | Finds customer reference numbers containing this text. | No | string |  
| CustomerOrderNumberSearchText | query | Finds customer order numbers containing this text. | No | string |  
| RemarksSearchText | query | Finds remarks containing this text. | No | string |  
  
#### Filter parameters: physical units and pressure types  
  
##### Physical units: PressureUnit, TemperatureUnit, SupplyUnit  
  
Although '*%FS*' is shown in the UI and listed in the JSON, the API parameter string used is '*Fs*'.  
  
```  
 ________________________  
|          |             |  
|   Unit   |  API string |  
|__________|_____________|  
|  %FS     |  Fs         |  
|  A       |  A          |  
|  K       |  K          |  
|  MOhm    |  MOhm       |  
|  MPa     |  MPa        |  
|  Ohm     |  Ohm        |  
|  Pa      |  Pa         |  
|  Torr    |  Torr       |  
|  V       |  V          |  
|  VDC     |  VDC        |  
|  atm     |  Atm        |  
|  bar     |  Bar        |  
|  cmH2O   |  CmH2O      |  
|  cmHg    |  CmHg       |  
|  ftH2O   |  FtH2O      |  
|  hPa     |  HPa        |  
|  inH2O   |  InH2O      |  
|  inHg    |  InHg       |  
|  kN/m2   |  KNM2       |  
|  kOhm    |  KOhm       |  
|  kPa     |  KPa        |  
|  kp/cm2  |  KpCm2      |  
|  lbf/ft2 |  LbfFt2     |  
|  mA      |  MA         |  
|  mH2O    |  MH2O       |  
|  mV      |  MV         |  
|  mV/V    |  MVV        |  
|  mV/mA   |  MVMA       |  
|  mbar    |  Mbar       |  
|  mmH2O   |  MmH2O      |  
|  mmHg    |  MmHg       |  
|  psi     |  Psi        |  
|  °C      |  C          |  
|________________________|  
```  
  
##### PressureTypes  
  
Although '*PA*' is shown in the UI and listed in the JSON, the API parameter string used is '*Pa*'.  
  
```  
 ______________________  
|        |             |  
|  Unit  |  API string |  
|________|_____________|  
|  PA    |  Pa         |  
|  PAA   |  Paa        |  
|  PD    |  Pd         |  
|  PR    |  Pr         |  
|  PRD   |  Prd        |  
|______________________|  
```  
  
### Example queries  
  
Please see <https://github.com/mycalibration/mycalibration.github.io>  
  
### Generate client software from the OpenAPI/Swagger schema  
  
Use [Swagger Editor](https://editor.swagger.io/) with the OpenAPI import URL:  
<https://mycalibrationapi.azurewebsites.net/swagger/v1/swagger.json>  
  
### Accessing the API with a permanent access token  
  
Two token types are available: a permanent access token and a temporary access token.  
  
The temporary access token provides API access through the [Swagger/OpenAPI UI](https://mycalibrationapi.azurewebsites.net/swagger/index.html) for a few hours after login.  
  
The permanent access token is used for programmatic access without a manual login.  
  
#### Temporary Access Token  
  
Get the temporary access token from **Profile Settings**:  
![Profile Settings](./media/temporary-access-token.png)  
  
In the [Swagger/OpenAPI UI](https://mycalibrationapi.azurewebsites.net/swagger/index.html), select **Authorize** and enter the temporary access token:  
![Profile Settings](./media/temporary-access-token-in-swagger.png)  
  
#### Permanent Access Token  
  
Currently, you must request a permanent access token from the KELLER myCalibration support team at <engineering@keller-pressure.com>.  
  
The supplied token must be sent as the `userOid` header value in every request. A bearer token and OAuth 2 authorization flow are then not required.  
![Using the Permanent Access Token](./media/permanent-access-token-postman.png)  
  
Use tools such as Postman, Insomnia, or curl to test the API.  
Programming examples are available in the [GitHub repository](https://github.com/mycalibration/mycalibration.github.io/).  
Here is a C# example:  
```csharp  
  var url         = "https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/Headers";  
  var httpRequest = (HttpWebRequest)WebRequest.Create(url);  
  
  // Add the permanent access token to the header with the userOid key  
  httpRequest.Headers["userOid"] = "eyJhbGciOiJIUzI1NiIsInR....";  
  
  string resultJsonText;  
  HttpWebResponse httpResponse = (HttpWebResponse)httpRequest.GetResponse();  
  using (var streamReader = new StreamReader(httpResponse.GetResponseStream()))  
  {  
    resultJsonText = streamReader.ReadToEnd();  
  }  
```  
  
---  
  
## 4) The JSON Schema  
  
  
### 4.1) Overview  
The JSON schema can be downloaded [here](https://github.com/mycalibration/mycalibration.github.io/blob/main/schema/keller-sensor-data.schema.v1.1.0.json) and converted to other formats with [Swagger Editor](https://editor.swagger.io/).  
  
| Root object | Explanation |  
| ------------ | ------------ |  
| version | Schema version using semantic versioning (`MAJOR.MINOR.PATCH`), e.g., `1.1.0` |
| header | Metadata identifying the sensor data |  
| compensationMethods | Mathematical compensation model and circuit data |  
| measurements | Measurement points on the temperature/pressure calibration curve |  
  
![JSON schema overview](./media/keller-sensor-data.png?raw=true)  
  
<style type="text/css">  
.tg  {border-collapse:collapse;border-spacing:0;}  
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;  
  overflow:hidden;padding:10px 5px;word-break:normal;}  
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;  
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}  
.tg .tg-0lax{text-align:left;vertical-align:top}  
</style>  
<table class="tg">  
<thead>  
  <tr>  
    <th class="tg-0lax">Root object</th>  
    <th class="tg-0lax">Object</th>  
    <th class="tg-0lax">Schema Description</th>  
    <th class="tg-0lax">Explanation</th>  
    <th class="tg-0lax">Type</th>  
    <th class="tg-0lax">Example</th>  
  </tr>  
</thead>  
<tbody>  
  <tr>  
    <td class="tg-0lax">version *</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">Version&nbsp;of the corresponding JSON Schema</td>  
    <td class="tg-0lax">Version&nbsp;for the schema with semantic versioning (MAJOR.MINOR.PATCH)</td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"1.1.0"</td>
  </tr>  
  <tr>  
    <td class="tg-0lax" rowspan="23">header&nbsp;*</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">Header data</td>  
    <td class="tg-0lax">Metadata to identify and catalog the calibration data stored in measurements</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax"> </td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">creationDate</td>  
    <td class="tg-0lax">File creation date</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"2022-03-22"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">orderTargetDispatchDate&nbsp;*</td>  
    <td class="tg-0lax">Targeted&nbsp;dispatch date of the order</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"2022-03-15"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">orderNumber&nbsp;*</td>  
    <td class="tg-0lax">KELLER purchase order&nbsp;number</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">int</td>  
    <td class="tg-0lax">9990016</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">orderPosition&nbsp;*</td>  
    <td class="tg-0lax">KELLER purchase order&nbsp;position</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">int</td>  
    <td class="tg-0lax">3</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">customerProductType&nbsp;*</td>  
    <td class="tg-0lax">Customer internal product&nbsp;type</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"9990016-123"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">pressureType&nbsp;*</td>  
    <td class="tg-0lax">Pressure type</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"PAA"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">productSeries&nbsp;*</td>  
    <td class="tg-0lax">KELLER product series</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"33X"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">productType&nbsp;*</td>  
    <td class="tg-0lax">KELLER product type</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"PAA-33X"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">productNumber&nbsp;*</td>  
    <td class="tg-0lax">KELLER product number</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"1234567.0001"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">serialNumber&nbsp;*</td>  
    <td class="tg-0lax">KELLER product serial&nbsp;number</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"I123456"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">compensatedPressureRange&nbsp;*</td>  
    <td class="tg-0lax">Pressure range over which the sensor's characteristics have been compensated</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">object</td>  
    <td class="tg-0lax">{"max":&nbsp;1.0,"min": 0.0,"unit": "bar"}</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">compensatedTemperatureRange&nbsp;*</td>  
    <td class="tg-0lax">Temperature range over which the sensor's characteristics have been compensated</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">object</td>  
    <td class="tg-0lax">{"max":&nbsp;70.0,  "min": 15.0, "unit": "°C"}</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax" rowspan="5">electricSupply&nbsp;*</td>  
    <td class="tg-0lax" rowspan="5">Nominal electric supply</td>  
    <td class="tg-0lax" rowspan="5"> <br><br><br><br></td>  
    <td class="tg-0lax" rowspan="5">object</td>  
    <td class="tg-0lax" rowspan="5">{"unit":&nbsp;"V","max": 24.0,"min": 4.5} or&nbsp;{"unit": "mA","magnitude": 1.0}</td>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
    <td class="tg-0lax">customerReferenceNumber&nbsp;*</td>  
    <td class="tg-0lax">Customer internal reference&nbsp;number</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"Jane&nbsp;Doe"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">remarks&nbsp;*</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">""</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">customerName&nbsp;*</td>  
    <td class="tg-0lax">Customer name</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"DemoData Inc."</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">customerNumber&nbsp;*</td>  
    <td class="tg-0lax">KELLER customer&nbsp;identification number</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">integer</td>  
    <td class="tg-0lax">9990016</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">customerOrderNumber&nbsp;*</td>  
    <td class="tg-0lax">Customer&nbsp;internal purchase order number</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"123456700012"</td>  
  </tr>  
  <tr>  
<td class="tg-0lax" rowspan="27">measurements[]*</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">Array&nbsp;of individual measurements. Item order corresponds to order in measurement&nbsp;sequence.</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">Array of Measurement</td>  
    <td class="tg-0lax"> </td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">reference *</td>  
    <td class="tg-0lax">KELLER&nbsp;reference to original measurement data</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">string</td>  
    <td class="tg-0lax">"TSX_ABCD567P89"</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">environment&nbsp;*</td>  
    <td class="tg-0lax">Real&nbsp;conditions of the measurement point environment</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">object</td>  
    <td class="tg-0lax">{<br>&nbsp;&nbsp;&nbsp;    "pressure": {<br>&nbsp;&nbsp;&nbsp;        "magnitude": 0.1000031,<br>&nbsp;&nbsp;&nbsp;        "unit": "bar"<br>&nbsp;&nbsp;&nbsp;    },<br>&nbsp;&nbsp;&nbsp;    "temperature": {<br>&nbsp;&nbsp;&nbsp;        "magnitude": 14.6304,<br>&nbsp;&nbsp;&nbsp;        "unit": "°C"<br>&nbsp;&nbsp;&nbsp;    },<br>&nbsp;&nbsp;&nbsp;    "barometer": {<br>&nbsp;&nbsp;&nbsp;        "magnitude": 0.970963,<br>&nbsp;&nbsp;&nbsp;        "unit": "bar"<br>&nbsp;&nbsp;&nbsp;    }<br>&nbsp;&nbsp;&nbsp;}</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">environmentTarget</td>  
    <td class="tg-0lax">Target&nbsp;conditions of the measurement point environment</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">object</td>  
    <td class="tg-0lax">{<br>&nbsp;&nbsp;&nbsp;    "pressure": {<br>&nbsp;&nbsp;&nbsp;        "magnitude": 0.1,<br>&nbsp;&nbsp;&nbsp;        "unit": "bar"<br>&nbsp;&nbsp;&nbsp;    },<br>&nbsp;&nbsp;&nbsp;    "temperature": {<br>&nbsp;&nbsp;&nbsp;        "magnitude": 15,<br>&nbsp;&nbsp;&nbsp;        "unit": "°C"<br>&nbsp;&nbsp;&nbsp;    }<br>&nbsp;&nbsp;&nbsp;}</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">raw</td>  
    <td class="tg-0lax">Raw measurement values</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">object</td>  
    <td class="tg-0lax">{<br>&nbsp;&nbsp;&nbsp;    "bridgeResistance": {<br>&nbsp;&nbsp;&nbsp;       &nbsp;"magnitude": 3391.10116554,<br>&nbsp;&nbsp;&nbsp;       &nbsp;"unit": "Ohm"<br>&nbsp;&nbsp;&nbsp;    },<br>&nbsp;&nbsp;&nbsp;    "signal": {<br>&nbsp;&nbsp;&nbsp;       &nbsp;"magnitude": 24.238461872,<br>&nbsp;&nbsp;&nbsp;        "unit":&nbsp;"mV"<br>&nbsp;&nbsp;&nbsp;    }<br>&nbsp;&nbsp;&nbsp;}</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax" rowspan="22">compensated</td>  
    <td class="tg-0lax" rowspan="22">Compensated&nbsp;measurement data by different compensation methods</td>  
    <td class="tg-0lax" rowspan="22"> <br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br></td>  
    <td class="tg-0lax" rowspan="22">object</td>  
    <td class="tg-0lax" rowspan="22">{<br>&nbsp;&nbsp;&nbsp;    "compensationCircuitOutputs": {<br>&nbsp;&nbsp;&nbsp;        "P1": {<br>&nbsp;&nbsp;&nbsp;            "measuredValue": {<br>&nbsp;&nbsp;&nbsp;                "magnitude": 0.03000106,<br>&nbsp;&nbsp;&nbsp;                "unit": "bar"<br>&nbsp;&nbsp;&nbsp;            },<br>&nbsp;&nbsp;&nbsp;            "nominalValue": {<br>&nbsp;&nbsp;&nbsp;                "magnitude": 0.02999711,<br>&nbsp;&nbsp;&nbsp;                "unit": "bar"<br>&nbsp;&nbsp;&nbsp;            }<br>&nbsp;&nbsp;&nbsp;        },<br>&nbsp;&nbsp;&nbsp;        "TOB1": {<br>&nbsp;&nbsp;&nbsp;            "measuredValue": {<br>&nbsp;&nbsp;&nbsp;                "magnitude": 14.59302,<br>&nbsp;&nbsp;&nbsp;                "unit": "°C"<br>&nbsp;&nbsp;&nbsp;            },<br>&nbsp;&nbsp;&nbsp;            "nominalValue": {<br>&nbsp;&nbsp;&nbsp;                "magnitude": 14.6313,<br>&nbsp;&nbsp;&nbsp;                "unit": "°C"<br>&nbsp;&nbsp;&nbsp;            }<br>&nbsp;&nbsp;&nbsp;        }<br>&nbsp;&nbsp;&nbsp;    }<br>&nbsp;&nbsp;&nbsp;}</td>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
  </tr>  
  <tr>  
    <td class="tg-0lax" rowspan="3">compensationMethods</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">Information on different&nbsp;compensation methods</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax"> </td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">mathematicalModels</td>  
    <td class="tg-0lax">A mathematical compensation&nbsp;model</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">object</td>  
    <td class="tg-0lax">{<br>&nbsp;&nbsp;&nbsp;    "MM0324": {<br>&nbsp;&nbsp;&nbsp;        "compensatedPressureRange": {<br>&nbsp;&nbsp;&nbsp;            "max": 0.35,<br>&nbsp;&nbsp;&nbsp;            "min": 0.03,<br>&nbsp;&nbsp;&nbsp;            "unit":&nbsp;"bar"<br>&nbsp;&nbsp;&nbsp;        },<br>&nbsp;&nbsp;&nbsp;        "compensatedTemperatureRange":&nbsp;{<br>&nbsp;&nbsp;&nbsp;            "max": 80.0,<br>&nbsp;&nbsp;&nbsp;            "min": -10.0,<br>&nbsp;&nbsp;&nbsp;            "unit":&nbsp;"°C"<br>&nbsp;&nbsp;&nbsp;        },<br>&nbsp;&nbsp;&nbsp;        "electricSupply": {<br>&nbsp;&nbsp;&nbsp;            "magnitude": 1.0,<br>&nbsp;&nbsp;&nbsp;            "unit":&nbsp;"mA"<br>&nbsp;&nbsp;&nbsp;        },<br>&nbsp;&nbsp;&nbsp;        "modelType":&nbsp;"MM0324",<br>&nbsp;&nbsp;&nbsp;        "parts": {<br>&nbsp;&nbsp;&nbsp;            "pressure": {<br>&nbsp;&nbsp;&nbsp;           &nbsp;    "coefficients": [[1.8578428692012365,&nbsp;-0.0017637338444390805, 6.089070597524738E-07, -9.469256273591509E-11,&nbsp;5.4899128873639585E-15],<br>&nbsp;&nbsp;&nbsp; [-0.0972735455799812, 0.00010464739112826799,&nbsp;-3.9404534306891384E-08, 6.5906859977677644E-12, -4.1433054700020206E-16],&nbsp;... etc. ]<br>&nbsp;&nbsp;&nbsp;               &nbsp;"description": "P  = f(Sig,R)",<br>&nbsp;&nbsp;&nbsp;                "inputs":&nbsp;["Sig", "Rb"],<br>&nbsp;&nbsp;&nbsp;                "output":&nbsp;"P"<br>&nbsp;&nbsp;&nbsp;            },<br>&nbsp;&nbsp;&nbsp;            "temperature": {<br>&nbsp;&nbsp;&nbsp;           &nbsp;    "coefficients": [[-7875.716974895135,&nbsp;4.720765539450497, -0.036522641391128374], [7.760050026358172, ...etc.&nbsp;],],<br>&nbsp;&nbsp;&nbsp;               &nbsp;"description": "T  = f(R,Sig)",<br>&nbsp;&nbsp;&nbsp;                "inputs":&nbsp;["Rb", "Sig"],<br>&nbsp;&nbsp;&nbsp;                "output":&nbsp;"T"<br>&nbsp;&nbsp;&nbsp;            }<br>&nbsp;&nbsp;&nbsp;        }<br>&nbsp;&nbsp;&nbsp;    }<br>&nbsp;&nbsp;&nbsp;}</td>  
  </tr>  
  <tr>  
    <td class="tg-0lax">compensationCircuit</td>  
    <td class="tg-0lax">Compensation circuit</td>  
    <td class="tg-0lax"> </td>  
    <td class="tg-0lax">object</td>  
    <td class="tg-0lax">&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;    "outputs": {<br>&nbsp;&nbsp;&nbsp;        "P1": {<br>&nbsp;&nbsp;&nbsp;            "description":&nbsp;"Pressure 1"<br>&nbsp;&nbsp;&nbsp;        },<br>&nbsp;&nbsp;&nbsp;        "TOB1": {<br>&nbsp;&nbsp;&nbsp;            "description":&nbsp;"Temperature 1"<br>&nbsp;&nbsp;&nbsp;        }<br>&nbsp;&nbsp;&nbsp;    },<br>&nbsp;&nbsp;&nbsp;    "description": "5432109.0004"<br>&nbsp;&nbsp;&nbsp;}</td>  
  </tr>  
</tbody>  
</table>  
  
---  
  
### 4.2) Special fields  
  
This chapter explains the special fields in the JSON data structure, organized into the main sections: version, header, measurements, and compensationMethods.  
  
#### 4.2.1) Version  
  
The **version** field contains the schema version using semantic versioning (`MAJOR.MINOR.PATCH`), e.g., `"1.1.0"`.
  
![Version](./media/image-20250715-131339.png)  
  
#### 4.2.2) Header  
  
The **header** object contains metadata used to identify and catalog the calibration data stored in the measurements.  
  
![Header](./media/image-20250715-131506.png)  
  
##### 4.2.2.1) creationDate, orderTargetDispatchDate, orderNumber, orderPosition  
  
Basic order and identification information:  
  
- **creationDate**: File creation date (format: `YYYY-MM-DD`)  
- **orderTargetDispatchDate**: Target dispatch date of the order  
- **orderNumber**: KELLER purchase order number  
- **orderPosition**: KELLER purchase order position  
  
![Header Basic Fields](./media/image-20250715-132037.png)  
  
##### 4.2.2.2) customerOrderNumber, customerReferenceNumber, customerProductType  
  
Customer-specific identification fields:  
  
- **customerOrderNumber**: Customer internal purchase order number  
- **customerReferenceNumber**: Customer internal reference number  
- **customerProductType**: Customer internal product type  
  
![Customer Fields](./media/image-20250715-132100.png)  
  
##### 4.2.2.3) pressureType, productSeries, productType, productNumber, serialNumber  
  
Product identification fields:  
  
- **pressureType**: Type of pressure measurement (e.g., "PA", "PAA", "PR", "PRD", "PD")  
- **productSeries**: KELLER product series (e.g., "33X", "10LHP", "25Y")  
- **productType**: KELLER product type (e.g., "PAA-33X")  
- **productNumber**: KELLER product number  
- **serialNumber**: KELLER product serial number (unique identifier)  
  
![Product Fields](./media/image-20250715-132823.png)  
  
##### 4.2.2.4) compensatedPressureRange  
  
The **compensatedPressureRange** object defines the pressure range over which the sensor's characteristics have been compensated.  
  
Structure:  
- **min**: Minimum pressure value  
- **max**: Maximum pressure value  
- **unit**: Pressure unit (e.g., "bar", "Pa", "psi")  
  
Example: `{"min": 0.0, "max": 1.0, "unit": "bar"}`  
  
![Compensated Pressure Range](./media/image-20250715-140227.png)  
  
##### 4.2.2.5) compensatedTemperatureRange  
  
The **compensatedTemperatureRange** object defines the temperature range over which the sensor's characteristics have been compensated.  
  
Structure:  
- **min**: Minimum temperature value  
- **max**: Maximum temperature value  
- **unit**: Temperature unit (e.g., "°C", "K")  
  
Example: `{"min": 15.0, "max": 70.0, "unit": "°C"}`  
  
![Compensated Temperature Range](./media/image-20250715-142201.png)  
  
##### 4.2.2.6) electricSupply  
  
The **electricSupply** object defines the nominal electrical supply. It can be specified in two ways:  
  
**Option 1 — Range specification:**  
- **min**: Minimum supply value  
- **max**: Maximum supply value  
- **unit**: Supply unit (e.g., "V", "VDC")  
  
Example: `{"min": 4.5, "max": 24.0, "unit": "V"}`  
  
**Option 2 — Magnitude specification:**  
- **magnitude**: Supply magnitude value  
- **unit**: Supply unit (e.g., "mA")  
  
Example: `{"magnitude": 1.0, "unit": "mA"}`  
  
![Electric Supply](./media/image-20250715-142239.png)  
  
##### 4.2.2.7) remarks, customerName, customerNumber  
  
Additional metadata fields:  
  
- **remarks**: Optional remarks or notes  
- **customerName**: Customer name  
- **customerNumber**: KELLER customer identification number  
  
![Additional Header Fields](./media/image-20250715-142441.png)  
  
#### 4.2.3) Measurement  
  
The **measurements** array contains individual measurement points from the calibration process. Each entry represents a calibration point with specific environmental conditions and measured values.  
  
![Measurements Array](./media/image-20250715-143445.png)  
  
##### 4.2.3.1) reference  
  
The **reference** field contains KELLER's internal reference to the original measurement data, providing traceability to calibration records.  
  
Example: `"TSX_ABCD567P89"`  
  
![Measurement Reference](./media/image-20250715-143458.png)  
  
##### 4.2.3.2) environment  
  
The **environment** object contains the actual (real) conditions during the measurement:  
  
**Subfields:**  
- **pressure**: Object with `magnitude` and `unit`  
- **temperature**: Object with `magnitude` and `unit`  
- **barometer**: Atmospheric pressure at the measurement point
- **supply**: Actual electrical supply at the measurement point, when recorded. Unlike `header.electricSupply`, this is not the nominal supply specification.
  
Example:  
```json  
{  
  "pressure": {"magnitude": 0.1000031, "unit": "bar"},  
  "temperature": {"magnitude": 14.6304, "unit": "°C"},  
  "barometer": {"magnitude": 0.970963, "unit": "bar"}  
}  
```  
  
![Environment](./media/image-20250715-145518.png)  
  
##### 4.2.3.3) environmentTarget  
  
The **environmentTarget** object contains the target (intended) conditions for the measurement point:  
  
**Subfields:**  
- **pressure**: Object with `magnitude` and `unit`  
- **temperature**: Object with `magnitude` and `unit`  
  
Example:  
```json  
{  
  "pressure": {"magnitude": 0.1, "unit": "bar"},  
  "temperature": {"magnitude": 15, "unit": "°C"}  
}  
```  
  
The difference between **environment** and **environmentTarget** indicates the deviation from ideal calibration conditions.  
  
![Environment Target](./media/image-20250715-150638.png)  
  
##### 4.2.3.4) raw  
  
The **raw** object contains uncompensated, raw measurement values directly from the sensor:  
  
**Subfields:**  
- **bridgeResistance** (called **Rb** in some resistor-compensation exports): Bridge resistance at the measurement point, typically reported in `Ohm`
- **signal**: Object with `magnitude` (e.g., in mV or mA) and `unit`  
  
Example:  
```json  
{  
  "bridgeResistance": {"magnitude": 3391.10116554, "unit": "Ohm"},  
  "signal": {"magnitude": 24.238461872, "unit": "mV"}  
}  
```  
  
These raw values serve as inputs for compensation calculations.  
  
##### 4.2.3.5) compensated  
  
The **compensated** object contains measurement data produced by applying compensation methods:  
  
**Structure:**  
- **compensationCircuitOutputs**: Object containing named outputs (e.g., "P1", "TOB1")  
  - Each output has:  
    - **measuredValue**: Reported result with `magnitude` and `unit`; this can be a calculated value
    - **nominalValue**: Required; either an object with `magnitude` and `unit` (the expected ideal value) or `null` when no nominal value is available
- **mathematicalModels**: Optional object containing compensated values for each applicable mathematical model  
  
Example:  
```json  
{  
  "compensationCircuitOutputs": {  
    "P1": {  
      "measuredValue": {"magnitude": 0.03000106, "unit": "bar"},  
      "nominalValue": {"magnitude": 0.02999711, "unit": "bar"}  
    },  
    "TOB1": {  
      "measuredValue": {"magnitude": 14.59302, "unit": "°C"},  
      "nominalValue": {"magnitude": 14.6313, "unit": "°C"}  
    }  
  }  
}  
```  
  
##### 4.2.3.6) Temperature and linearity tests for resistor compensation

**Temperature-related zero-point tests (`_TKN`).** Each temperature test point can record the target temperature in `environmentTarget.temperature` and the actual temperature, atmospheric pressure, and electrical supply in `environment`. `raw.signal` is the uncompensated zero-point signal. To match a value on the calibration card, such as the bridge resistance, use the record for the corresponding temperature point.

The following calibration-card results are reported in `compensated.compensationCircuitOutputs` for the temperature point:

| JSON key | Calibration-card result |
| --- | --- |
| `ZeroR12` | Zero-point signal after applying the selected `R1` or `R2` correction only (card column `R1/R2`). |
| `Zero` | Zero-point signal after applying both the temperature and offset corrections (card column `Comp`). At the reference temperature, this is the calculated offset shown on the card. |
| `ZeroFS` | Residual temperature-related zero-point error after both corrections (card column `dZero`). |

**Linearity tests (`_LIN`).** At each pressure test point, `environmentTarget.pressure` gives the target pressure, `environment.pressure` gives the reported test pressure, and `raw.signal` gives the signal change at that pressure. Target temperature and actual test conditions follow the same `environmentTarget` / `environment` split where recorded.

When available, the calculated linearity and sensitivity results are also reported in `compensated.compensationCircuitOutputs`:

| JSON key | Meaning |
| --- | --- |
| `LNORM_Linearity` | Nonlinearity relative to a best-fit straight line constrained to pass through zero. |
| `LBFSL_Linearity` | Nonlinearity relative to a best-fit straight line that need not pass through zero. |
| `LNORM_Sensitivity`, `LBFSL_Sensitivity` | Sensitivity values for the corresponding fits. |
| `Sensitivity_effective` | Effective sensor sensitivity at room temperature with the selected `R1` or `R2` correction applied. |

Read `measuredValue.unit` rather than inferring the unit from the key. When no nominal value is available, `nominalValue` can be `null`; it does not mean zero.

#### 4.2.4) CompensationMethods  
  
The **compensationMethods** object contains information about different compensation methods used to correct sensor readings.  
  
##### 4.2.4.1) mathematicalModels  
  
The **mathematicalModels** object contains one or more mathematical compensation models, each identified by a model name (e.g., `"MM0324"`).  
  
**Each model contains:**  
- **modelType**: Type identifier (e.g., "MM0324")  
- **compensatedPressureRange**: Valid pressure range for this model (object with `min`, `max`, and `unit`)  
- **compensatedTemperatureRange**: Valid temperature range for this model (object with `min`, `max`, and `unit`)  
- **electricSupply**: Electrical supply specification (object with `magnitude` and `unit`)  
- **parts**: Object containing pressure and temperature calculation formulas  
- **productNumber**: Optional KELLER product number to which the model applies  
  
###### 4.2.4.1.1) parts.pressure  
  
The **pressure** part of the mathematical model contains:  
  
- **description**: Formula description (e.g., `"P = f(Sig,R)"`)  
- **inputs**: Array of input variable names (e.g., `["Sig", "Rb"]`)  
- **output**: Output variable name (e.g., `"P"`)  
- **coefficients**: 2D array of polynomial coefficients  
  
The coefficients are used in polynomial equations to calculate compensated pressure from raw sensor values.  
  
###### 4.2.4.1.2) parts.temperature  
  
The **temperature** part of the mathematical model contains:  
  
- **description**: Formula description (e.g., `"T = f(R,Sig)"`)  
- **inputs**: Array of input variable names (e.g., `["Rb", "Sig"]`)  
- **output**: Output variable name (e.g., `"T"`)  
- **coefficients**: 2D array of polynomial coefficients  
  
The coefficients are used in polynomial equations to calculate compensated temperature from raw sensor values.  
  
##### 4.2.4.2) compensationCircuit  
  
The **compensationCircuit** object describes the compensation circuit configuration:  
  
**Structure:**  
- **description**: Description or identifier of the compensation circuit (often contains the product number)  
- **outputs**: Object containing named circuit entries, such as measurement channels or compensation resistors
  - Each output has a **description** field explaining what it represents (e.g., `"Pressure 1"`, `"Temperature 1"`)  
  - An output may also have **magnitude** and **unit**. Include both or omit both.
  
For measurement channels such as `P1` and `TOB1`, the same names are used in the **compensated** section of measurements. Resistor entries describe the circuit settings, not the per-measurement results.
  
Example:  
```json  
{  
  "description": "5432109.0004",  
  "outputs": {  
    "P1": {"description": "Pressure 1"},  
    "TOB1": {"description": "Temperature 1"}  
  }  
}  
```  
  
###### 4.2.4.2.1) Compensation resistors (R1-R4)

For resistor compensation, look for the calculated resistor values in `compensationMethods.compensationCircuit.outputs`:

| Resistor positions | Purpose |
| --- | --- |
| `R1` or `R2` | Compensates for temperature-related drift of the sensor's zero-point signal (TKN). The calibration card labels the alternatives `R1 (+)` and `R2 (-)`; these signs do not indicate negative resistance values. |
| `R3` or `R4` | Corrects the remaining zero-point offset at the reference temperature. |

The resistor positions reported depend on the calibration setup. Do not expect every export to use all four positions. In schema 1.1.0, a resistance value is stored as `magnitude` and `unit` together. For example, a `compensationCircuit` using `R1` and `R4` could look like this:

```json
{
  "description": "ResistorCompensation",
  "outputs": {
    "R1": {"description": "R1", "magnitude": 820000.0, "unit": "Ohm"},
    "R4": {"description": "R4", "magnitude": 22.0, "unit": "Ohm"}
  }
}
```

#### 4.2.5) Complete Structure Overview  
  
The data flows as follows:  
  
1. **Raw sensor readings** (bridgeResistance, signal)  
2. **Compensation methods** apply mathematical models and coefficients.  
3. **Compensated outputs** can include pressure, temperature, or calibration results such as zero offset and linearity.
4. **Nominal values**, when available, provide the expected values for comparison.
  
---  
  
## 5) Sample Software  
  
GitHub repository: [https://github.com/mycalibration/mycalibration.github.io/](https://github.com/mycalibration/mycalibration.github.io/)  
  
- **/docs**  *- Content of the documentation page <https://mycalibration.github.io/>*  
- **/samples**  
  - **/api**  
    - [**/csharp-dotnet/simple**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/api/csharp-dotnet/simple) *- Simple C# example to show how to get data from the API and parse it.*  
    - [**/csharp-dotnet/swagger-codegen**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/api/csharp-dotnet/swagger-codegen) *- Generated C# client based on the OpenAPI file.*  
    - [**/python/simple**](https://github.com/mycalibration/mycalibration.github.io/blob/main/samples/api/python/simple/get-data.py) *- Simple Python example showing how to retrieve and parse API data.*  
    - [**/python/swagger-codegen**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/api/python/swagger-codegen) *- Generated Python client based on the OpenAPI file.*  
    - [**/labview/simple**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/api/labview/simple/) *- LabVIEW example showing API access with a permanent access token and response extraction.*  
  - [**/data-model/KellerSensorData.cs**](https://github.com/mycalibration/mycalibration.github.io/blob/main/samples/data-model/KellerSensorData.cs) *- C# classes implementing the data schema structure.*  
  - **/json-to-csv**  
    - [**/json-to-csv-converter**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/json-to-csv/json-to-csv-converter/) *- Converter source demonstrating conversion from JSON data to the legacy TXT/CSV formats.*  
    - [**/ConverterUsageSample/Program.cs**](https://github.com/mycalibration/mycalibration.github.io/blob/main/samples/json-to-csv/ConverterUsageSample/Program.cs) *- Example use of the converter.*  
    - [**/OnlineConverterBlazorApp**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/json-to-csv/OnlineConverterBlazorApp/) *- Blazor WebAssembly example that converts JSON data to the legacy text formats.*  
  - [**/combined/WinFormsApp**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/combined/WinFormsApp) *- Windows Forms demo app (C# with .NET 6) showing how to retrieve API data, deserialize it into C# objects, and convert it to the legacy TXT/CSV formats with the [**json-to-csv-converter**](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/json-to-csv/json-to-csv-converter/).*  
- [**/schema/keller-sensor-data.schema.v1.1.0.json**](https://github.com/mycalibration/mycalibration.github.io/blob/main/schema/keller-sensor-data.schema.v1.1.0.json)  *- The myCalibration JSON schema*  
  
- Online JSON-to-legacy-text converter: [https://mycalibration.github.io/converter](https://mycalibration.github.io/converter)  
  
---  
  
## 6) FAQ  
  
- ***Can I try out the «myCalibration» service?***  
 Yes. Use the user 'Demo1234' and its password 'Demo1234'. This gives you access to a demo account with some valid demo data.  
  
- ***How can I automatically download the data and store it in my database, SCADA system, or file system?***  
 Use the Web API ([https://mycalibrationapi.azurewebsites.net/](https://mycalibrationapi.azurewebsites.net/)) with a permanent access token to access the data on demand through REST queries. Use meaningful filter parameters and retrieve the data periodically.  
  
- ***What is the easiest way to develop software to download the data?***  
 Open-source sample software is available in the [GitHub repository](https://github.com/mycalibration/mycalibration.github.io/).  
 Use the [Swagger UI](https://mycalibrationapi.azurewebsites.net/swagger/index.html) with a temporary access token to become familiar with the filter parameters.  
 Use the [Swagger/OpenAPI file](https://mycalibrationapi.azurewebsites.net/swagger/v1/swagger.json) to generate a client in your preferred language with a tool such as [Swagger Editor](https://editor.swagger.io/) (C#, Go, HTML, Java, JavaScript, Python, PHP, Scala, TypeScript, and others).  
  
- ***I have the JSON files. How do I parse them to extract the information I need?***  
 The JSON files conform to a [JSON schema](https://github.com/mycalibration/mycalibration.github.io/blob/main/schema/keller-sensor-data.schema.v1.1.0.json). This schema can be used to generate code that parses the data. See [JSON Schema's implementation list](https://json-schema.org/implementations.html#generators-from-schemas).  
 [quicktype](https://app.quicktype.io/) was used to generate the [C# data classes](https://github.com/mycalibration/mycalibration.github.io/blob/main/samples/data-model/KellerSensorData.cs) that make JSON deserialization straightforward.  
 The [converter example](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/json-to-csv/json-to-csv-converter/myCalibration.Converters) demonstrates parsing the JSON and converting it to the legacy TXT/CSV formats.  
  
- ***How do I find new data? Is there a notification system?***  
No. There is no notification system, so you must query the API periodically. Available approaches include:  
  - Check the number of calibration datasets periodically with `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/Count`. If the count increases, retrieve the new data.  
  - Load all metadata with `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/Headers` and compare it with previously downloaded data, using **ProductNumber** and **SerialNumber**.  
  - Do not rely solely on the dispatch date to find new data. It is the planned delivery date, and production or shipment can occur out of sequence.  
  - Use `PUT https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/New`. This endpoint marks returned data as requested internally, so a subsequent request may return no data.  
  - Store the identifier strings, retrieve the current list with `GET /v1/CalibrationData/List`, and compare the lists. Download new IDs with a query such as `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData?IncludedIds=12345&IncludedIds=12346`.  
  - Use `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/New?since=<UTC-date-time>` to retrieve data ingested after the specified UTC date and time.  
  - Use `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/List/New?since=<UTC-date-time>` to retrieve only identifiers for newly ingested data. The identifier strings can then be used as lookup keys during synchronization.  
  
- ***What are the best practices when using the API? Which endpoints should I use?***  
  A typical integration has two steps:  
  1. Periodically retrieve new data and store it in your database or file system.  
  2. Extract the coefficients and other information from the JSON and use them to program or calibrate the sensor.  
  - Use `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/Count` to compare the available dataset count with the number stored locally.  
  - Alternatively, retrieve all metadata with `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/Headers`. These are the fields displayed in the web app columns.  
  - All metadata fields can be used as download filters. Enable **Developer Mode** in the web app to view the active filter parameters and the resulting API request.  
  - Prefer `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData` for downloads. It returns all filtered JSON datasets.  
  - If you have serial numbers, use them as filter parameters and download the required JSON content.  
  - Prefer direct downloads over `GET https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/Export`.  
  - Implement retries and other error handling because API requests may occasionally fail or time out.  
  
- ***What makes files unique? Is the serial number sufficient for identification?***  
The product number and serial number are generally sufficient to identify a sensor dataset.  
A JSON filename has this structure:  
`{Product Number}_{Serial Number}_{File Creation Date}_{MathMod Number}.json`  
For example: **100715.0244_X12345_2023-04-06_0123.json**  
In rare cases, a sensor is returned to KELLER for recalibration, so the file creation date is part of the filename.  
Some customers purchase sensors with multiple MathMods, typically for different pressure or temperature ranges. The MathMod number therefore distinguishes these files.  
  
- ***What happens when multiple entries have the same serial number?***  
This can happen when a sensor is returned for repair or recalibration. The serial number is then no longer unique. The most recent entry is normally the relevant one and can be identified by the **File Creation Date** column.  
  
- ***How can I get only new data from the API?***  
Use `PUT https://mycalibrationapi.azurewebsites.net/v1/CalibrationData/New` instead of retrieving all data with `GET /v1/CalibrationData`. This returns data not previously requested through that endpoint and marks it as requested, so it will not be returned by a subsequent `PUT` request. The optional `countOfHoursDataWasAlreadyRequested` or `countOfHoursDataWasAlreadyAssigned` parameters can include data marked within the specified period.  
  
- ***Where can I see the Terms & Conditions?***  
[myCalibration Terms and Conditions](https://prodspakellercloud.blob.core.windows.net/mycalibration/assets/Nutzungsbedingungen_and_Terms_and_conditions_myCalibration_2026.pdf)  
  
- ***I tried the converter, but it does not produce a 1:1 copy of the TXT file I am used to. Why?***  
The converter is a proof of concept showing that nearly all information in the TXT/CSV files is also available in the JSON file. It is not a 1:1 conversion and must not be used in production.  
  
- ***I have used these TestRun.txt and CSV files for years. Why should I switch to JSON?***  
 The available examples simplify the transition to JSON. [The converter example](https://github.com/mycalibration/mycalibration.github.io/tree/main/samples/json-to-csv/json-to-csv-converter/myCalibration.Converters) shows how to access the JSON data and extract required values such as coefficients.  
 The [online converter](https://mycalibration.github.io/converter) also demonstrates how to extract data from JSON files.  
  
- ***Is this platform secure? Are any standards used?***  
 Yes. Customer data is accessible only after an individual login and cannot be viewed by other customers. The platform follows security best practices, undergoes audits, and uses Microsoft Azure Active Directory B2C for authentication.  
  
  The «myCalibration» platform uses Microsoft Azure data centers for access, storage, and authentication. The data center is located in the EU and is subject to EU regulations, including the General Data Protection Regulation (GDPR). <https://www.microsoft.com/de-de/TrustCenter/Privacy/gdpr/default.aspx>  
  No relevant personal data is stored.  
 Microsoft publishes its compliance commitments and certifications through the [Azure Trusted Cloud overview](https://azure.microsoft.com/en-us/overview/trusted-cloud/), the [Microsoft Azure compliance offering list](https://www.microsoft.com/en-us/trustcenter/compliance/complianceofferings), and its [industry certification information](https://azure.microsoft.com/en-us/blog/microsoft-azure-leads-the-industry-in-iso-certifications/).  
  
- ***Where do I get a permanent access token to access the API?***  
 Temporary and permanent access tokens can be viewed in the web app under **Profile Settings**, which is accessible from the company-name button.  
 A temporary access token is always available for use with the [Swagger/OpenAPI UI](https://mycalibrationapi.azurewebsites.net/swagger/index.html).  
 If the permanent access token is not visible, request the required authorization and a permanent token from <engineering@keller-pressure.com>.  
  
 - ***How do I use the permanent access token to access the API?***  
 See [Accessing the API with a permanent access token](#accessing-the-api-with-a-permanent-access-token).  
  
---  
  
## 7) Roadmap  
  
- Update release notes and planned maintenance windows.  
- Add documentation for the new **Pressure Line Dependency** field.  
  
---  
  
## 8) Release Notes  
  
See the [release notes](https://mycalibration.github.io/release-notes).  
