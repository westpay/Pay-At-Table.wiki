# Pay@Table Protocol

The protocol between the terminal and the Pay@Table server is a simple one that uses XML messages.  

The key points of the protocol are:
- All messages originate from the terminal.
- Every message from the terminal is a request, and each one expects a response from the server.
- A new connection to the server is opened for each request / response pair.
- The default port number for the server is **45017**.  This is configurable in the Pay@Table module if necessary.

## Table of contents
1. [Message header](#message-header)
2. [Message structure](#message-structure)
3. [Message types](#message-types)
4. [Direct payment](#direct-transactions-in-paytable)

## Message header
Every message that is sent has a four-byte header to indicate the length of the following data.  This header is encoded MSB first, so a XML message that is 700 bytes long, which is 0x2BC, would have a header encoded as:

```java
0x00 0x00 0x02 0xBC
```

followed by the XML message.  The whole packet would, therefore, be 704 bytes long.
The server should allow a zero-length message, i.e. a packet that is only four zero bytes and nothing else.  This is valid in protocol terms since it indicates a packet with zero payload.  This could be used by the terminal to verify that the connection to the ECR works, but without sending any meaningful or problematic data.

## Message structure
Every message between the terminal and server has the same XML structure in the outer layers.  Each message is encapsulated in a “rtmp” element, and then within either a “request” or “response” element, such as this example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="19" serialNumber="1043000833" type="OpenTable" terminalId="80000091" tableId="2" waiterId="1" />
</rtmp>
```

### Request / response message types
The request / response type is defined in the **type** attribute of the request / response element.  It takes one of the following values:

|Type                |Purpose                                            |
|:-------------------|:--------------------------------------------------|
|[Login](#login)           |Requests the name of a waiter.                     |
|[OpenTable](#opentable)       |Requests details of an open table.                 |
|[UpdateTable](#updatetable)     |Registers a payment on a table.                    |
|[CloseTable](#closetable)      |Indicates that a table can be closed.              |
|[FetchDepartments](#fetchdepartments)|Requests a list of departments and fetch modes.    |
|[FetchTables](#fetchtables)    |Requests a list of open tables.                    |
|[TableReceipt](#tablereceipt)    |Requests the data needed for a table receipt.      |
|[ReleaseTable](#releasetable)    |Indicates that an open table can be released.      |
|[ProFormaReceipt](#proformareceipt) |Requests the data required for a pro-forma receipt.|

The request and response elements have a minimum set of attributes that are present in every instance.  

They are:

|Attribute           |Usage                                            | Purpose |
|--------------------|-------------------------------------------------|---------|
|``protocol``        |Request and response      |Indicates the protocol level.  The value at time of writing is fixed at “2.0”.|
|``sequenceNumber``  |Request and response      |Indicates a sequence number in the request, and the response must use the same value.  This allows the sender to match the response to the request.
|``type``     |Request and response                   |The message type.  The response much use the same value, whether it recognises the value or not. |
|``terminalId``      |Request only              |Indicates the terminal ID to the server.|
|``responseCode``|Response only    |Indicates the outcome of the response.|

The request and response elements also use a set of optional attributes that are dependent on context.  

They are:

|Attribute           |Usage                                            | Purpose |
|--------------------|-------------------------------------------------|---------|
|``tableId``|Request only|Indicates the table ID that has been selected on the terminal.|
|``waiterId``|Request only|Indicates the waiter ID that has been selected on the terminal.|
|``departmentId``|Request only|Indicates the department ID that has been selected on the terminal.|
|``modeId``|Request only|Indicates the mode ID that has been selected on the terminal.|
|``amount``|Request only|Provides the transaction amount to the server.|
|``extra``|Request only|Provides the tip amount to the server.|
|``paymentType``|Request only|Indicates the type of payment method used, either “cash” or “card”.|
|``referenceNumber``|Request only|Indicates the transaction reference number, which is used if any later follow-up is needed.|
|``financialInstitution``|Request only|Provides a three-letter code for the bank / payment provider behind a payment.  Not used with cash payments.|
|``tableText``|Response only|Provides an optional label that identifies the table.  Used only in listing FetchTables responses.|
|``controlBox``|Response only|Indicates the control box number on a table receipt.|
|``footer``|Response only|Holds text for a receipt footer.|
|``header``|Response only|Holds text for a receipt header.|
|``receiptNumber``|Response only|Indicates the receipt number.|
|``receiptContent``|Response only|Provides the preformatted table or proforma receipt if present.|

### Error handling and response codes 

Pay@Table uses a very small set of response code values.  This is simply because the context of an error is very specific to the server, and the server is therefore best placed to describe what the error is.

Response codes are interpreted as follows:

|Code           |Meaning                                            | Purpose |
|--------------------|-------------------------------------------------|---------|
|``0``|Success.|The server should return this when the request was successfully handled.|
|``80``|Generic error|Indicates that the server was unable to handle the request.|
|``81``|Waiter ID invalid|Indicates that the server does not recognise the waiter ID or that the waiter ID is invalid.|


## Message types

### Login
The Login message requests the name of a waiter. This allows the terminal to show the name of a waiter rather than just an id.

If a waiter element is provided in the response, and the waiter ID in the response matches the ID entered on the terminal, then the terminal will use the waiter name.  Otherwise it will continue to display the waiter ID as it is currently.  The waiter name can be set to an empty string if there is no name to be shown.  This will prevent the ID being displayed, but will also avoid the need to have a name available.
If the waiter ID is invalid the server can respond with the appropriate error response to indicate this.

The waiter name will persist until a new waiter ID is required.  The terminal will not store a set of ID / name pairs because this can change beyond the terminal’s knowledge.

#### Example

**Request:**
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="1" serialNumber="1553D2112" type="Login" terminalId="80000984" waiterId="1" departmentId="" modeId="" />
</rtmp>
```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="1" serialNumber="1553D2112" type="Login" responseCode="0" errorString="">
    <waiter id="1" name="Íñigo Jones" />
  </response>
</rtmp>
```

### FetchDepartments
The FetchDepartments request asks the server to provide a list of departments and fetch modes.  

When responding to a FetchDepartments request the server can provide a departments element, which contains zero or more department elements.

Each department element has three attributes:
- **id:**  the ID of the department, which will be included in FetchTables requests.
- **label:**  the name of the department that will be used on-screen in the Pay@Table module.

Each department element contains a **modes** element, which contains one or more **mode** elements.  Each mode element has three attributes:
- **id:**  the ID of the fetch mode, which will be included in FetchTables requests.
- **label:**  the name of the fetch mode that will be used on-screen in the Pay@Table module.
- **prompt:**  the prompt that will be used on-screen in the Pay@Table module to ask for a search term, e.g. a table number, or a ticket number, etc.

#### Using departments and fetch modes
Each department element provides information on a department / section / centre.  These could be physically separate areas within a restaurant, or they may be functionally different.  The purpose of these departments is to allow the server to filter the list of tables that are offered to the terminal in a FetchTables response.
When the waiter selects a department and a fetch mode, the IDs are sent to the server in a FetchTables request, in the departmentId and modeId attributes respectively.  For example, here the waiter has selected the ‘Restaurant’ department and the ‘Tables’ fetch mode:
```xml
<request protocol="2.0" sequenceNumber="9" serialNumber="1043000833" type="FetchTables" terminalId="80000091" tableId="1" waiterId="1" departmentId="d1" modeId="table" />
```

The department list example above re-uses the mode ID values (“table”, “ticket”, and “bar”) in each department, but the server could assign unique mode IDs to simplify understanding the FetchTables request, e.g. a mode ID of “restaurant_tables” would combine the department and mode into a single expression.

There are no rules to control how the server interprets these department and mode combinations.  Using the example above, a combination of the “bar” department and the “bar” mode would tell the server to only fetch bar tabs, while the “bar” department and the “ticket” mode might say that the terminal in the bar area is being used to handle takeaway tickets so maybe the server will return takeaway tickets first but also, after the tickets, a list of open bar tabs for flexibility.  It is up to the server developers to work out the best use of this according to the needs of the working environment.

Note that the department list will sometimes be fetched before a **waiter ID** has been entered.  The server must, therefore, be able to work with an empty waiterId attribute.

#### Example

**Request:**
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="2" serialNumber="1553D2112" type="FetchDepartments" terminalId="80000984" waiterId="1" />
</rtmp>
```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="2" serialNumber="1553D2112" type="FetchDepartments" responseCode="0">
    <departments>
      <department id="d1" label="Restaurant">
        <modes>
          <mode id="table" label="Tables" prompt="Table #" />
          <mode id="bar" label="Bar tabs" prompt="Bar tab" />
          <mode id="ticket" label="Tickets" prompt="Ticket #" />
        </modes>
      </department>
      <department id="out" label="Outside seating">
        <modes>
          <mode id="table" label="Tables" prompt="Table #" />
          <mode id="bar" label="Bar tabs" prompt="Bar tab" />
        </modes>
      </department>
      <department id="bar" label="Bar area">
        <modes>
          <mode id="bar" label="Bar tabs" prompt="Bar tab" />
          <mode id="table" label="Tables" prompt="Table #" />
          <mode id="ticket" label="Tickets" prompt="Ticket #" />
        </modes>
      </department>
      <department id="takeaway" label="Takeaway">
        <modes>
          <mode id="ticket" label="Tickets" prompt="Ticket #" />
          <mode id="table" label="Tables" prompt="Table #" />
          <mode id="bar" label="Bar tabs" prompt="Bar tab" />
        </modes>
      </department>
    </departments>
  </response>
</rtmp>
```

### FetchTables

The FetchTables request asks the server to provide a list of open tables.  The request may include a table ID that has been entered by the waiter on the terminal.  This table ID can be treated as a precise match, in which case no more than one table would be returned, or as a search term that would cause multiple tables to be returned.  The exact interpretation of it is up to the server.

If no table ID is provided then the server should return all the open tables that are appropriate, given the waiter, department and fetch mode IDs.

The FetchTables response should contain a list of table elements. If the FetchTables responses contain **tableText** attributes then that text will be used in the list of tables that are presented to the waiter. If not, the table ID is used.

- If more than one table element is provided then the waiter will be prompted to select a table from the list.
- If only one table element is provided then that is selected automatically.

#### Example

**Request:**
```xml
<rtmp>
  <request protocol="2.0" sequenceNumber="41" serialNumber="1043000833" type="FetchTables" terminalId="80000091" waiterId="1" departmentId="d1" modeId="table" />
</rtmp>

```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="41" serialNumber="1043000833" type="FetchTables" responseCode="0">
    <table tableId="1" totalAmount="53850">
      <payments />
      <order>
        <food name="Lasagna" price="12500" count="2.5" />
        <food name="Vitlöksbröd" price="4500" count="2" />
        <food name="Kronenbourg" price="6800" count="2" />
      </order>
    </table>
    <table tableId="3" totalAmount="20000">
      <payments>
        <payment type="card" amount="20000" />
      </payments>
      <order>
        <food name="Burger" price="20000" count="1" />
      </order>
    </table>
    <table tableId="6" totalAmount="254100">
      <payments />
      <order>
        <food name="Yellowtail Sashimi" price="15500" count="1" />
        <food name="Grillat rökt sidfläsk" price="8500" count="2" />
        <food name="Entrecôte" price="46500" count="1" />
        <food name="Oxfilé" price="44500" count="1" />
        <food name="Lammasado" price="32000" count="1" />
        <food name="Achaval-Ferrer malbec" price="89000" count="1" />
        <food name="Kaffe" price="3200" count="3" />
      </order>
    </table>
  </response>
</rtmp>
```

###	OpenTable
The OpenTable message requests details of an open table. An open table is one where there is a payment to be made.

The OpenTable response should contain a single table element, assuming the requested **table ID** is valid.

Note that the department and mode IDs are included in the request if they have been set. These can help the server to interpret the value entered as the **table ID**.

A table element has two attributes:

- **tableId:** The ID of this table
- **totalAmount:** The total order amount for this table.  This is not the amount remaining to pay, it is the total whether paid or unpaid.

```
NOTE: All amounts in Pay@Table are expressed in subunits of the currency that is configured in the terminal.  

So, for example, an amount of €145.00, £145.00 or 145:- is represented as 14500.
```

The table element can contain a payments element, which contains zero or more payment elements.  These record payments that have been made on the terminal.  Each payment element has two attributes:

- **type:**  the payment method used, either or “card”.
- **amount:**  the amount of the payment in sub-units.

The table element can also contain an order element, which contains zero or more food nodes.  These tell the terminal which individual items have been ordered for the table.  Each order element has three attributes:

- **name:**  the name or label of the item.
- **price:**  the price in sub-units of the item.
-	**count:**  the number of these items in the order.

#### Example

**Request:**
```xml
<rtmp>
  <request protocol="2.0" sequenceNumber="56" serialNumber="1043000833" type="OpenTable" terminalId="80000091" tableId="6" waiterId="1" departmentId="d1" modeId="table" />
</rtmp>
```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="56" serialNumber="1043000833" type="OpenTable" responseCode="0">
    <table tableId="6" totalAmount="254100">
      <payments>
        <payment type="card" amount="45000" />
        <payment type="card" amount="60000" />
      </payments>
      <order>
        <food name="Yellowtail Sashimi" price="15500" count="1" />
        <food name="Grillat rökt sidfläsk" price="8500" count="2" />
        <food name="Entrecôte" price="46500" count="1" />
        <food name="Oxfilé" price="44500" count="1" />
        <food name="Lammasado" price="32000" count="1" />
        <food name="Achaval-Ferrer malbec" price="89000" count="1" />
        <food name="Kaffe" price="3200" count="3" />
      </order>
    </table>
  </response>
</rtmp>
```

### UpdateTable

The UpdateTable request informs the server that a payment has been taken for a table. In addition to the standard attributes, it Includes:

- The amount in sub-units,
- The value of any tip that was given,
- The payment method,
- The transaction reference,
- The financial institution, if the payment type is not cash.

The UpdateTable request also contains the transaction receipt data. The receipt data is located in the element **receipt**.

The response, if successful, should contain an updated table element for the selected table.

#### Example

**Request:**
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="16" serialNumber="1553D2112" type="UpdateTable" terminalId="80000471" tableId="9" waiterId="1" amount="16500" extra="0" paymentType="CARD" referenceNumber="800004712594" financialInstitution="QQQ">
    <receipt>
      <ReceiptData>
        <AcquirerReference>290007700</AcquirerReference>
        <AlternativePaymentMethod />
        <AuthorisedAmounts>
          <CashAdvanceChargeAmount>0</CashAdvanceChargeAmount>
          <CashbackAmount>0</CashbackAmount>
          <GratuityAmount>0</GratuityAmount>
          <SelectedCurrency>0</SelectedCurrency>
          <TotalAmount>16500</TotalAmount>
          <VatAmount>0</VatAmount>
        </AuthorisedAmounts>
        <ApprovalCode>020959</ApprovalCode>
        <Approved>true</Approved>
        <AuthorisationMethod>Online</AuthorisationMethod>
        <AuthorisationResponseCode>001</AuthorisationResponseCode>
        <AuthorisingEntity>CardIssuer</AuthorisingEntity>
        <CardType>Visa Credit</CardType>
        <CardholderName>
        </CardholderName>
        <ContactlessScheme>None</ContactlessScheme>
        <CurrencyCode>SEK</CurrencyCode>
        <DCC>
          <CardScheme>V</CardScheme>
          <CardholderDisclaimer>I have been offered a choice of currencies and have chosen to accept DCC and pay in USD at today's exchange rate. DCC provided by Elavon Merchant Services. Elavon Merchant Services receive Foreign Exchange Services from US Bank.</CardholderDisclaimer>
          <ConvertedAmount>1720</ConvertedAmount>
          <ConvertedExtra>0</ConvertedExtra>
          <CurrencyCode>USD</CurrencyCode>
          <ExchangeRate>0.104224</ExchangeRate>
          <Exponent>2</Exponent>
          <MarkupDescription>
          </MarkupDescription>
          <MarkupFormatted>3.50</MarkupFormatted>
          <MerchantDisclaimer>I have been offered a choice of currencies and have chosen to accept DCC and pay in USD at today's exchange rate. DCC provided by Elavon Merchant Services. Elavon Merchant Services receive Foreign Exchange Services from US Bank.</MerchantDisclaimer>
          <RateProvider>ELAVON</RateProvider>
          <Source>ELAVON MERCHANT SERVICES</Source>
          <TimeStamp>2024-10-03T11:19:36Z</TimeStamp>
        </DCC>
        <DebitCredit>NoSelection</DebitCredit>
        <DenialText>NONE</DenialText>
        <EMV>
          <AID>A0000000031010</AID>
          <EmvAuthorisationResponseCode>001</EmvAuthorisationResponseCode>
          <TSI>F800</TSI>
          <TVR>0080008000</TVR>
        </EMV>
        <ExpiryDate>2412</ExpiryDate>
        <FinancialInstitution>QQQ</FinancialInstitution>
        <MerchantInformation>
          <Address>Upplands Väsby</Address>
          <BankAgentName>
          </BankAgentName>
          <CategoryCode>
          </CategoryCode>
          <City>Storstaden</City>
          <Name>Elavon SE</Name>
          <OrganisationNumber>555555-5555</OrganisationNumber>
          <PhoneNumber>
          </PhoneNumber>
          <ZipCode>123456</ZipCode>
        </MerchantInformation>
        <ReferenceNumber>800004712594</ReferenceNumber>
        <Timestamp>2024-10-03T11:19:23Z</Timestamp>
        <Transaction>
          <CardEntryMethod>ChipInserted</CardEntryMethod>
          <PanSequenceNumber>0</PanSequenceNumber>
          <PaymentCardNumber>************0043</PaymentCardNumber>
          <TransactionType>Purchase</TransactionType>
        </Transaction>
        <Verification>PINOffline</Verification>
        <IsReversal>false</IsReversal>
      </ReceiptData>
    </receipt>
  </request>
</rtmp>
```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="8" serialNumber="1553D2112" type="UpdateTable" responseCode="0">
    <table tableId="1" tableText="tbl 1" totalAmount="60850" extra="3042">
      <payments>
        <payment type="CARD" amount="60850" />
      </payments>
      <order>
        <food name="AutoPasta" price="12500" count="2.5" />
        <food name="ÅåÆæØøÅåÄäÖö char test" price="4500" count="2" />
        <food name="Ärtsoppa" price="7000" count="1" />
        <food name="AutoCake" price="6800" count="2" />
      </order>
    </table>
  </response>
</rtmp>
```

### TableReceipt

The TableReceipt request asks the server to provide details for an accountable receipt.  This can be requested by the waiter when the table has been closed and there is nothing more to pay.

The TableReceipt response element supports additional attributes:

- controlBox
- receiptNumber
- header
- footer
- receiptContent

The TableReceipt response contains a **table** element along with one or more **vat** elements that provide the VAT component of the payments. The **vat** element indicate the value added tax (VAT) components of the bill.

Each vat element has two attributes:
- **percent:**  The VAT percentage band.
- **amount:**  The total VAT amount, in sub-units, for this band.


#### Example

**Request:**
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="9" serialNumber="1553D2112" type="TableReceipt" terminalId="80000984" tableId="1" waiterId="1" departmentId="d1" />
</rtmp>
```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="9" serialNumber="1553D2112" type="TableReceipt" responseCode="0" controlBox="1" footer="Receipt footer text&#xD;&#xA;End of receipt" header="WestPay restaurant&#xD;&#xA;Very long lines like this should wrap around by magic." receiptNumber="3">
    <table tableId="1" tableText="tbl 1" totalAmount="60850" extra="3042">
      <payments>
        <payment type="CARD" amount="60850" />
      </payments>
      <order>
        <food name="AutoPasta" price="12500" count="2.5" />
        <food name="ÅåÆæØøÅåÄäÖö char test" price="4500" count="2" />
        <food name="Ärtsoppa" price="7000" count="1" />
        <food name="AutoCake" price="6800" count="2" />
      </order>
    </table>
    <vat percent="12" amount="2316" />
    <vat percent="25" amount="2875" />
  </response>
</rtmp>
```

### CloseTable

The CloseTable requests informs the server that a **table** has been completely paid for.   The response, if successful, should contain an updated table element for the selected table.

Note that the server could ignore CloseTable requests, since it already knows when a table is paid for from the UpdateTable requests.  So the server could implement an auto-closing methodology instead of waiting for the CloseTable request.

#### Example

**Request:**
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="10" serialNumber="1553D2112" type="CloseTable" terminalId="80000984" tableId="1" />
</rtmp>

```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="10" serialNumber="1553D2112" type="CloseTable" responseCode="0">
    <table tableId="1" tableText="tbl 1" totalAmount="60850" extra="3042">
      <payments>
        <payment type="CARD" amount="60850" />
      </payments>
      <order>
        <food name="AutoPasta" price="12500" count="2.5" />
        <food name="ÅåÆæØøÅåÄäÖö char test" price="4500" count="2" />
        <food name="Ärtsoppa" price="7000" count="1" />
        <food name="AutoCake" price="6800" count="2" />
      </order>
    </table>
  </response>
</rtmp>
```

### ReleaseTable

The ReleaseTable request informs the server that the waiter is finished with a table, even though the table may still have payments to be made.

The purpose of this message is to allow the server to implement a table locking mechanism if it wants to ensure that only one waiter can modify a table at a time.  If this is required then in the period between an OpenTable and a corresponding ReleaseTable or CloseTable the table would be considered locked to the waiter ID being used in these requests, and an OpenTable performed by a different waiter ID would get an error response with an appropriate error message.

If no locking mechanism is needed then the server can simply return a success response but otherwise ignore this message.

#### Example

**Request:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="12" serialNumber="1043000833" type="ReleaseTable" terminalId="80000091" tableId="1" waiterId="1" />
</rtmp>
```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="12" serialNumber="1043000833" type="ReleaseTable" responseCode="0" />
</rtmp>
```

### ProFormaReceipt

The ProFormaReceipt request asks the server for the data required to be able to print a pro-forma receipt.  The waiter can request a pro-forma receipt whenever a payment is being made.

The ProFormaReceipt response should contain a single **table** element.

The ProFormaReceipt response element support one additional attribute:

- receiptContent

#### Example

**Request:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <request protocol="2.0" sequenceNumber="5" serialNumber="1043000833" type="ProFormaReceipt" terminalId="80000091" tableId="6" />
</rtmp>
```

**Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<rtmp>
  <response protocol="2.0" sequenceNumber="5" serialNumber="1043000833" type="ProFormaReceipt" responseCode="0">
    <table tableId="6" totalAmount="254100">
      <payments>
        <payment type="card" amount="42400" />
      </payments>
      <order>
        <food name="Yellowtail Sashimi" price="15500" count="1" />
        <food name="Grillat rökt sidfläsk" price="8500" count="2" />
        <food name="Entrecôte" price="46500" count="1" />
        <food name="Oxfilé" price="44500" count="1" />
        <food name="Lammasado" price="32000" count="1" />
        <food name="Achaval-Ferrer malbec" price="89000" count="1" />
        <food name="Kaffe" price="3200" count="3" />
      </order>
    </table>
  </response>
</rtmp>
```

## Direct Transactions in Pay@Table

Direct Transactions in Pay@Table allow the ECR to perform transactions directly and thus bypass the normal Pay@Table process of selecting a department and a table that the transaction is related to. 

### Separate communication channel

In Pay@Table network traffic always begins in the terminal with a request and the server provides a response, that is the client is on the terminal and the server on the ECR.  
Regarding direct transaction it is the opposite, the server is on the terminal and the client on the ECR. The direct transaction adds a new communications channel, where the Pay@Table module listens for incoming messages on a socket connection.  This will run alongside the existing communications functionality.

### Security

Direct transactions will only be accepted from the same IP address that is configured for Pay@Table, and the direct transaction requests must include the terminal’s ID so that the terminal knows the message has been sent to the correct device.

### Messaging

For simplicity the direct transaction messaging will involve a single request sent to the terminal and a single response.  The request will include the details of the transaction to be performed, and the response will include the transaction response and receipt details (where appropriate).

The messaging will include status details to handle errors.

### Network connection

The Pay@Table component will operate a socket server.  It will listen on the same port number that is configured for use with Pay@Table.  So if, for example, the Pay@Table component is configured to connect to the server on port 45017 (which is the default) then the Pay@Table will listen on port 45017 for direct transaction messages.

Note that the direct transactions server will use the port number that is configured at the time when it is started.  If the port number is changed on the terminal then that will not impact the direct transactions server until the next time the server is started.

Each message, in either direction, will begin with a four-byte header that indicates the length, MSB first, of the message contents that follow.  This is the same mechanism that is used for Pay@Table messaging.

The Pay@Table component will only accept connections from IP address that is configured for the Pay@Table server.  This is to ensure that the terminal ‘belongs’ to a single server.

### Direct transaction availability

The Pay@Table component will only allow direct transactions while it is idle.  This means the Pay@Table component must be at the stage of getting the waiter ID or the table ID.  If the waiter has selected a table then the Pay@Table component will not allow any direct transactions until the table has been finished processing (typically this means when a CloseTable or ReleaseTable message has been completed with the Pay@Table server).

Note that the direct payments will not be available if the Pay@Table module is configured for Pay@Bar mode.  In this case the login request’s direct attribute will have the ‘unavailable’ value.

### Receipts

The Pay@Table module will not automatically print receipts when it is handling a direct transaction from the server, but printing can be enabled if required.  
In common with other ECR-driven protocols, the receipt printing will be handled by the ECR that initiated the transaction.

The ECR will get the data elements needed to produce a receipt, rather than a pre-formatted version.

### Status codes

The message wrapper, covered below, has a status attribute in responses.  The values of the status attribute are listed below. Where the result is not 0 the *errorString* attribute will contain further details of the failure.

|Error code          |Description                                        |
|:-------------------|:--------------------------------------------------|
|``0``|Successful transaction.  “Success” here refers to processing the message and starting the transaction.  It does not refer to whether or not a transaction is approved.|
|``0x100``|Unspecified error.  Only used if one of the other error codes does not apply.  The errorString attribute will give more details.|
|``0x101``|Terminal is busy.  This can mean a transaction is already in progress, or the Pay@Table application is preparing to run a transaction.|
|``0x102``|Transaction not valid.  This could be an invalid transaction type, or some other problem with the requested transaction.|
|``0x103``|Message not valid.  The XML message in patdirect could not be de-serialised from XML.|
|``0x104``|No transaction available. When an abort is requested, but no transaction is pending.|
|``0x105``|No transaction match. When an abort is requested, but the pending transaction is not the same as the one the abort request concern.|

### Message wrapper

Direct transaction messages will have a common outer XML block.  This block will be a ‘patdirect’ element that indicates the protocol version, message ID, message type, and terminal ID.

There will be three types of wrapper message, request, response and abort.

Request message:

```xml
<?xml version="1.0" encoding="utf-8"?>
<patdirect protocol="1.0" type="request" id="msg1" terminalId="80000091">
...  transaction details go in here
</patdirect>
```

Response message:

```xml
<?xml version="1.0" encoding="utf-8"?>
<patdirect protocol="1.0" type="response" id="msg1" terminalId="80000091" status="0" errorString="" >
...  transaction result and receipt details go in here
</patdirect>
```

Abort message:

```xml
<?xml version="1.0" encoding="utf-8"?>
<patdirect protocol="1.0" type="abort" id="msg1" terminalId="80000091" />
```

The response will echo the message ID (from the ‘id’ attribute) so that the sender can match the response to the request.

The abort message is sent to the terminal to request that an ongoing transaction should be aborted.  The client should then wait for a response message containing the transaction result and receipt.

```
Note:  there is no guarantee that the transaction will be aborted – if the transaction was already complete when the abort message was sent then there is nothing to abort, and the transaction result will not be affected by the abort request.
```

### Perform a transaction

To start a transaction below steps needs to be performed.

1.	Use the defined interface [Transaction request interface](#transaction-request-interface) for the transaction request.

2.	Create an instance of the TransactionData class, and populate it according to the requirements of the transaction. Create instances of any contained classes that are needed.

3.	Use the XmlSerializer class to create an XML serialised representation of the TransactionData class.

4.	Provide that XML within the patdirect element.

#### Transaction request interface
 ```java
enum class TransactionType(val value: String) {
    Purchase("Purchase"),
    Refund("Refund"),
    Reversal("Reversal"),
    Login("Login"),
    CashAdvance("CashAdvance"),
    ReversedAcquiring("ReversedAcquiring"),
    None("None")
}

enum class TransactionFeatures(val value: Long) {
    None(0),
    Tipping(2),
    DCC(4),
    PinBypass(8),
    Contactless(16),
    VoiceReferral(32),
    All(4294967295)
}

enum class Prompts {
    AmountPlusExtra,  // Shows "Amount + Extra" on screen for tip entry
    TotalAmount       // Shows "Total amount" on screen for tip entry
}

data class TransactionAmounts(
    @get:JsonProperty("TotalAmount") var totalAmount: Long = 0,
    @get:JsonProperty("CashbackAmount") var cashbackAmount: Long = 0,
    @get:JsonProperty("VatAmount") var vatAmount: Long = 0,
    @get:JsonProperty("CashAdvanceChargeAmount") var cashAdvanceChargeAmount: Long = 0,
    @get:JsonProperty("GratuityAmount") var gratuityAmount: Long = 0,
    @get:JsonProperty("SelectedCurrency") var selectedCurrency: Int = 0
)

data class TipCustomisation(
    @get:JsonProperty("MaximumTip") var maximumTip: Long = 0,
    @get:JsonProperty("TipPrompt") var tipPrompt: Prompts = Prompts.AmountPlusExtra,
    @get:JsonProperty("AllowSkipOnOk") var allowSkipOnOk: Boolean = false
)

data class TransactionOptions(
    @get:JsonProperty("DisabledFeatures") var disableFeatures: MutableList<TransactionFeatures>? = mutableListOf(TransactionFeatures.Contactless),
    @get:JsonProperty("TippingRules") var tippingRules: TipCustomisation? = TipCustomisation()
)

data class TransactionData(
    @get:JsonProperty("Type") var type: TransactionType = TransactionType.Purchase,
    @get:JsonProperty("Amounts") var amounts: TransactionAmounts? = TransactionAmounts(),
    @get:JsonProperty("RetrievalReference") var retrievalReference: String? = null,
    @get:JsonProperty("Options") var options: TransactionOptions? = null
)
```

Here is an example of creating a TransactionData instance:
```java
var transaction = new TransactionData();
transaction.Amounts = new TransactionAmounts(608.50, 0, 0, 0);
transaction.Type = TransactionType.Purchase;
transaction.Options = new TransactionOptions();
transaction.Options.DisabledFeatures.Add(TransactionFeatures.PinBypass);
transaction.Options.DisabledFeatures.Add(TransactionFeatures.Tipping);
```

When the instance of TransactionData is done, it can then be processed like this:
```java
XmlDocument xd = new XmlDocument();
XmlSerializer s = new XmlSerializer(typeof(TransactionData));
using (MemoryStream ms = new MemoryStream())
{
    s.Serialize(ms, transaction);
    ms.Flush();
    ms.Seek(0, SeekOrigin.Begin);
    xd.Load(ms);
}
// The first node, index 0, is the XML doctype header.
// The serialised transaction data is the second node.
XmlNode xmlTransaction = xd.ChildNodes[1]; 
```

The TransactionData instance, in XML, is now in xmlTransaction.  The actual XML looks like this:
```xml
  <TransactionData xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Type>Purchase</Type>
    <Amounts>
      <TotalAmount>60850</TotalAmount>
      <CashbackAmount>0</CashbackAmount>
      <VatAmount>0</VatAmount>
      <CashAdvanceChargeAmount>0</CashAdvanceChargeAmount>
      <GratuityAmount>0</GratuityAmount>
      <SelectedCurrency>0</SelectedCurrency>
    </Amounts>
    <Options>
      <DisabledFeatures />
      <TippingRules>
        <MaximumTip>60850</MaximumTip>
        <TipPrompt>AmountPlusExtra</TipPrompt>
        <AllowSkipOnOk>true</AllowSkipOnOk>
      </TippingRules>
      <SelectedCurrency>0</SelectedCurrency>
    </Options>
  </TransactionData>
```

The value of using serialisation, however, means that the transaction can be set up in a class instance, making use of default values, enumerations, etc. and this means the XML that results is guaranteed to be correct.

The resulting XmlNode can then be added to the message as a child of the *patdirect* element.

When this is received in the Pay@Table component, the component will attempt to de-serialise the contents as a TransactionData class and the result will be identical to the TransactionData class instance that was set up in the ECR.

### Handling a transaction result

The response received from the terminal will normally contain two child elements under patdirect. One is an instance of the TransactionReport class and the other is an instance of the ReceiptData class.  There will only be a ReceiptData if a card is accepted during the transaction.  If, for example, the transaction is cancelled or fails before a card is accepted then there will be no receipt data.

#### Transaction response interface
```java
data class TransactionInfo(
    @get:JsonProperty("TransactionType") var transactionType: TransactionType = TransactionType.Purchase,
    @get:JsonProperty("PaymentCardNumber") var paymentCardNumber: String = "",
    @get:JsonProperty("CardEntryMethod") var cardEntryMethod: EntryMethod = EntryMethod.ChipInserted,
    @get:JsonProperty("PanSequenceNumber") var panSequenceNumber: Byte = 0
)

data class EmvData(
    @get:JsonProperty("AID") var aid: String = "",
    @get:JsonProperty("TVR") var tvr: String = "",
    @get:JsonProperty("TSI") var tsi: String = "",
    @get:JsonProperty("EmvAuthorisationResponseCode") var emvAuthorisationResponseCode: String = ""
)

@JsonAutoDetect(fieldVisibility = JsonAutoDetect.Visibility.ANY)
data class MerchantData(
    @get:JsonProperty("Name") var name : String = "",
    @get:JsonProperty("Address") var address : String = "",
    @get:JsonProperty("City") var city : String = "",
    @get:JsonProperty("ZipCode") var zipCode : String = "",
    @get:JsonProperty("PhoneNumber") var phoneNumber : String = "",
    @get:JsonProperty("OrganisationNumber") var organisationNumber : String = "",
    @get:JsonProperty("CategoryCode") var categoryCode : String = "",
    @get:JsonProperty("BankAgentName") var bankAgentName : String = "",
)

data class DccData(
    @get:JsonProperty("CurrencyCode") var currencyCode: String = "",
    @get:JsonProperty("ConvertedAmount") var convertedAmount: Long = 0,
    @get:JsonProperty("ConvertedExtra") var convertedExtra: Long = 0,
    @get:JsonProperty("Exponent") var exponent: Int = 0,
    @get:JsonProperty("ExchangeRate") var exchangeRate: String = "",
    @get:JsonProperty("RateProvider") var rateProvider: String = "",
    @get:JsonProperty("Source") var source: String = "",
    @get:JsonProperty("TimeStamp") var timeStamp: String = "",
    @get:JsonProperty("MarkupFormatted") var markupFormatted: String = "",
    @get:JsonProperty("MarkupDescription") var markupDescription: String = "",
    @get:JsonProperty("CardScheme") var cardScheme: String = "",
    @get:JsonProperty("MerchantDisclaimer") var merchantDisclaimer: String = "",
    @get:JsonProperty("CardholderDisclaimer") var cardholderDisclaimer: String = "",
)

data class ReceiptData(
    @get:JsonProperty("Transaction") var transactionInfo: TransactionInfo = TransactionInfo(),
    @get:JsonProperty("Approved") var approved: Boolean = false,
    @get:JsonProperty("ApprovalCode") var approvalCode: String = "",
    @get:JsonProperty("AuthorisedAmounts") var amounts: TransactionAmounts = TransactionAmounts(),
    @get:JsonProperty("Verification") var verification: VerificationMethod = VerificationMethod.NoCVM,
    @get:JsonProperty("AuthorisationMethod") var authorisationMethod: AuthorisationMethod = AuthorisationMethod.None,
    @get:JsonProperty("AuthorisingEntity") var authorisingEntity: AuthorisingEntity = AuthorisingEntity.ManualEntry,
    @get:JsonProperty("AuthorisationResponseCode") var authorisationResponseCode: String = "",
    @get:JsonProperty("ReferenceNumber") var referenceNumber: String = "",
    @get:JsonProperty("FinancialInstitution") var financialInstitution: String = "",
    @get:JsonProperty("DenialText") var denialText: String = "",
    @get:JsonProperty("EMV") var emvData: EmvData? = null,
    @get:JsonProperty("CardType") var cardType: String = "",
    @get:JsonProperty("AlternativePaymentMethod") var alternativePaymentMethod: String? = null,
    @get:JsonProperty("Timestamp") var timestamp: String = "",
    @get:JsonProperty("CurrencyCode") var currencyCode: String = "",
    @get:JsonProperty("MerchantInformation") var merchantData: MerchantData = MerchantData(),
    @get:JsonProperty("AcquirerReference") var acquirerReference: String = "",
    @get:JsonProperty("DebitCredit") var debitCredit: DebitCreditSelection = DebitCreditSelection.NoSelection,
    @get:JsonProperty("IsReversal") var isReversal: Boolean = false,
    @get:JsonProperty("CardholderName") var cardholderName: String = "",
    @get:JsonProperty("ExpiryDate") var expiryDate: String = "",
    @get:JsonProperty("DCC") var dccData: DccData? = null,
    @get:JsonProperty("ContactlessScheme") var contactlessScheme: ContactlessCardSchemes = ContactlessCardSchemes.ContactlessOther,
)

data class TransactionReport(
    @get:JsonProperty("Result") var result: TransactionResult = TransactionResult.Success,
    @get:JsonProperty("DiagnosticText") var diagnosticText: String = ""
)
```

The mechanism for deserialising is like this:

```java
XmlDocument receivedXml = new XmlDocument();
XmlNode txnResult = receivedXml.SelectSingleNode("TransactionReport");
if (txnResult != null)
{
    XmlSerializer deserialise = new XmlSerializer(typeof(TransactionReport));
    using (XmlNodeReader nr = new XmlNodeReader(txnResult))
    {
        TransactionReport tr = deserialise.Deserialize(nr) as TransactionReport;
    }
}
```
(NOTE: above code is an example, and may need to be modified.)

### Limitations

#### Transaction types
The TransactionData class allows for several transaction types.  The Pay@Table module will only allow purchase, refund, and reversal transactions.

#### Signature verification
If signature verification is needed then the cashier must verify the cardholder signature after the transaction is complete.  If the signature is not valid then the transaction must be reversed.

#### Voice referral
If a transaction requires voice referral then it will be declined by the Pay@Table component.

#### Obscure card requirements
If a card is configured to require any of the following checks or additional pieces of information, the transaction will be declined:
- Payment code
- Embossed imprint

#### VAT amount
Some cards are configured so that they must ask for a VAT amount.  If this happens, a VAT amount of zero will be specified by the Pay@Table component.

#### Fallback to magstripe
There is functionality in the payment application where if a chip card is swiped in the magnetic stripe reader then the ECR can choose whether or not to accept the card.  The Pay@Table component will not allow this fallback.

#### DCC refund
DCC refund is not supported.