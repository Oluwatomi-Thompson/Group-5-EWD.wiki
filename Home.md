<html>
<body>
<!--StartFragment--><h1 data-start="351" data-end="375">📄 API DOCUMENTATION</h1>
<h2 data-start="376" data-end="416">Mobile Money SMS Transaction REST API</h2>
<hr data-start="418" data-end="421">
<h1 data-start="423" data-end="443">

 1. INTRODUCTION</h1>
<p data-start="445" data-end="710">This API is part of a Mobile Money (MoMo) SMS processing system. It provides secure access to transaction records stored in an XML dataset (<code data-start="585" data-end="606">modified_sms_v2.xml</code>). The API allows clients to perform CRUD operations (Create, Read, Update, Delete) on transaction data.</p>
<p data-start="712" data-end="815">The system is built using Python’s built-in <code data-start="756" data-end="769">http.server</code> module and follows RESTful design principles.</p>

<hr data-start="817" data-end="820">
<h1 data-start="822" data-end="838"> 2. BASE URL</h1>
<pre class="overflow-visible! px-0!" data-start="840" data-end="873"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>http://127.0.0.1:8000</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="875" data-end="878">
<h1 data-start="880" data-end="913"> 3. AUTHENTICATION &amp; SECURITY</h1>
<h2 data-start="915" data-end="942"> Authentication Method</h2>
<p data-start="943" data-end="981">The API uses <strong data-start="956" data-end="980">Basic Authentication</strong>.</p>
<h2 data-start="983" data-end="1006"> Valid Credentials</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Username | Password
-- | --
admin | momo2025
group5 | password123




4.<hr data-start="817" data-end="820">
<h1 data-start="822" data-end="838"> 2. DATA FORMAT</h1>

Each transaction is stored in XML and converted to JSON for API responses.

XML Structure
<transactions>
    <transaction>
        <id>1</id>
        <type>send</type>
        <amount>5000</amount>
        <sender>A</sender>
        <receiver>B</receiver>
        <timestamp>2026-05-30</timestamp>
    </transaction>
</transactions>



5.<hr data-start="817" data-end="820">
<h1 data-start="822" data-end="838"> 2. API ENDPOINTS (CRUD OPERATIONS)/h1>


5.1 Get all Transactions
Endpoint
GET /transactions
Description

Returns all transaction records from the XML file.

Example Request
curl.exe -u admin:momo2025 http://127.0.0.1:8000/transactions
Example Response (200 OK)
[
  {
    "id": 1,
    "type": "send",
    "amount": 5000,
    "sender": "A",
    "receiver": "B",
    "timestamp": "2026-05-30"
  }
]
Error Response (401 Unauthorized)
{
  "error": "Unauthorized",
  "message": "Invalid or missing credentials"
}
5.2 GET TRANSACTION BY ID
Endpoint
GET /transactions/{id}
Description
Returns a single transaction matching the given ID.

Example Request
curl.exe -u admin:momo2025 http://127.0.0.1:8000/transactions/1
<img width="947" height="303" alt="image" src="https://github.com/user-attachments/assets/730a3490-9d82-42ee-8d40-9cedb81b252d" />

Response (200 OK)
{
  "id": 1,
  "type": "send",
  "amount": 5000,
  "sender": "A",
  "receiver": "B"
}
Error (404 Not Found)
{
  "error": "Not Found",
  "message": "Transaction does not exist"
}
5.3 CREATE TRANSACTION (POST)
Endpoint
POST /transactions
Description

Creates a new transaction and stores it in the XML file.

Request Body
{
  "type": "send",
  "amount": 7000,
  "sender": "A",
  "receiver": "B"
}
Example Request
curl.exe -u admin:momo2025 -X POST http://127.0.0.1:8000/transactions -H "Content-Type: application/json" --data-binary "@payload.json"
Success Response (201 Created)

<img width="441" height="272" alt="image" src="https://github.com/user-attachments/assets/f4cb19a0-aa4a-45e4-be79-f4b00b5a376d" />

{
  "status": "created",
  "message": "Transaction saved successfully",
  "transaction_id": 2
}
Error Response (400 Bad Request)
{
  "error": "Bad Request",
  "message": "Invalid JSON body"
}
5.4 UPDATE TRANSACTION (PUT)
Endpoint
PUT /transactions/{id}
Description

Updates an existing transaction.

Example Request
curl.exe -u admin:momo2025 -X PUT "http://127.0.0.1:8000/transactions/1" -H "Content-Type: application/json" --data-binary "@update.json"
Response (200 OK)
{
  "message": "Transaction updated successfully"
}
<img width="747" height="328" alt="image" src="https://github.com/user-attachments/assets/a17e3f2d-b68b-44a7-a32e-c31cdbbd49a9" />

5.5 DELETE TRANSACTION
Endpoint
DELETE /transactions/{id}
Description

Deletes a transaction from the XML file.

Example Request
curl.exe -u admin:momo2025 -X DELETE http://127.0.0.1:8000/transactions/1
Response (200 OK)
{
  "message": "Transaction deleted successfully"
}
<img width="742" height="97" alt="image" src="https://github.com/user-attachments/assets/06297427-8192-4ce4-980d-4163c68b9281" />

Error Response (404 Not Found)
{
  "error": "Not Found",
  "message": "Transaction does not exist"
}
</div></div>

<html>
<body>
<!--StartFragment--><h1 data-start="4531" data-end="4573">6. DATA STRUCTURES &amp; ALGORITHMS (DSA)</h1>
<h2 data-start="4575" data-end="4594"> Linear Search</h2>
<ul data-start="4595" data-end="4669">
<li data-start="4595" data-end="4641">
Iterates through all transactions one by one
</li>

<li data-start="4642" data-end="4669">
Time Complexity: <strong data-start="4661" data-end="4669">O(n)</strong>
</li>
</ul>
<h2 data-start="4671" data-end="4693"> Dictionary Lookup</h2>
<ul data-start="4694" data-end="4756">
<li data-start="4694" data-end="4728">
Uses a HashMap (id → transaction)

</li>
<li data-start="4729" data-end="4756">
Time Complexity: <strong data-start="4748" data-end="4756">O(1)</strong>
</li>
</ul>

<hr data-start="4758" data-end="4761">
<h2 data-start="4763" data-end="4779"> Comparison</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Method | Time Complexity | Efficiency
-- | -- | --
Linear Search | O(n) | Slow
Dictionary Lookup | O(1) | Fast

</div></div><!--EndFragment-->
</body>
</html>

 7. TESTING</h1>
<p data-start="5325" data-end="5350">The API was tested using:</p>
<ul data-start="5351" data-end="5371">
<li data-start="5351" data-end="5361">
curl.exe
</li>
<li data-start="5362" data-end="5371">
Postman
</li>
</ul>
<hr data-start="5373" data-end="5376">
<h2 data-start="5378" data-end="5401">✔ Test Cases Covered</h2>
<ul data-start="5403" data-end="5546">
<li data-start="5403" data-end="5439">
Successful GET with authentication
</li>
<li data-start="5440" data-end="5467">
Unauthorized access (401)
</li>
<li data-start="5468" data-end="5493">
Successful POST request
</li>
<li data-start="5494" data-end="5518">
Successful PUT request
</li>
<li data-start="5519" data-end="5546">
Successful DELETE request
</li>
</ul>
<hr data-start="5548" data-end="5551">
<h1 data-start="5553" data-end="5572">

 8. SCREENSHOTS</h1>
<p data-start="5574" data-end="5597">screenshots of:</p>
<ul data-start="5599" data-end="5735">
<li data-start="5599" data-end="5615">
Server running
</li>
<li data-start="5616" data-end="5637">
<img width="641" height="62" alt="image" src="https://github.com/user-attachments/assets/1445a13b-b6bf-4636-a6cb-3d8e8751b176" />

GET request success
</li>
<img width="925" height="930" alt="Screenshot 2026-05-30 211621" src="https://github.com/user-attachments/assets/858d5479-0564-4560-bec9-596f6f0182aa" />

<li data-start="5638" data-end="5660">
POST request success
</li>
<li data-start="5661" data-end="5682">
PUT request success
</li>
<li data-start="5683" data-end="5707">
DELETE request success
</li>
<li data-start="5708" data-end="5735">

Unauthorized access error
</li>
</ul>
<hr data-start="5737" data-end="5740">
<h1 data-start="5742" data-end="5760">

<hr data-start="4990" data-end="4993">
<h2 data-start="4995" data-end="5011"> COMMENT</h2>
<p data-start="5012" data-end="5131">Dictionary lookup is significantly faster because it directly accesses data using keys instead of scanning all records.</p>
<hr data-start="5133" data-end="5136">
<h2 data-start="5138" data-end="5166"> Improvement Suggestion</h2>
<p data-start="5167" data-end="5194">Other efficient structures:</p>
<ul data-start="5195" data-end="5301">
<li data-start="5195" data-end="5236">
Balanced Binary Search Trees (O(log n))
</li>
<li data-start="5237" data-end="5277">
Indexed databases (SQLite, PostgreSQL)
</li>

<li data-start="5278" data-end="5301">
Hash indexing systems
</li>
</ul>
<hr data-start="5303" data-end="5306">
<h1 data-start="5308" data-end="5323">

 9.CONCLUSION</h1>
<p data-start="5762" data-end="5964">The API successfully implements secure CRUD operations over XML data using Basic Authentication. The system demonstrates efficient data handling and comparison of search algorithms using DSA principles.</p>
<!--EndFragment-->
</body>
</html>