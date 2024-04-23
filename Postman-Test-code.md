## NodeJs

### `/latest` (GET)

```javascript
pm.test("Response status code is 200", function () {
    pm.expect(pm.response.code).to.equal(200);
});

pm.test("Verify that the 'id' is a non-negative integer", function () {
    const responseData = pm.response.json();

    pm.expect(responseData).to.be.an('array');
    pm.expect(responseData).to.have.lengthOf.at.least(1);

    responseData.forEach(function (data) {
        pm.expect(data.id).to.be.a('number');
        pm.expect(data.id).to.be.at.least(0);
    });
});

pm.test("Verify that 'ts' is a non-empty string", function () {
    const responseData = pm.response.json();

    pm.expect(responseData).to.be.an('array');

    responseData.forEach(function (data) {
        pm.expect(data.ts).to.be.a('string').and.to.have.lengthOf.at.least(1, "'ts' should be a non-empty string");
    });
});

pm.test("Verify that the 'temp_sensor' is a non-negative number", function () {
    const responseData = pm.response.json();

    pm.expect(responseData).to.be.an('array');
    responseData.forEach(function(data) {
        pm.expect(data.temp_sensor).to.be.a('number');
        pm.expect(data.temp_sensor).to.be.at.least(0);
    });
});
```
### `/history` (GET)

```javascript
pm.test("Response status code is 200", function () {
    pm.expect(pm.response.code).to.equal(200);
});

pm.test("Response is an array with at least one element", function () {
  const responseData = pm.response.json();
  
  pm.expect(responseData).to.be.an('array');
  pm.expect(responseData).to.have.lengthOf.at.least(1);
});


pm.test("Verify that the 'id' field is a non-negative integer", function () {
    const responseData = pm.response.json();

    pm.expect(responseData).to.be.an('array');
    responseData.forEach(function (data) {
        pm.expect(data.id).to.exist.and.to.be.a('number').and.to.satisfy(function (id) {
            return id >= 0;
        });
    });
});
```
### `/weather/id` (GET)

```javascript
pm.test("Response status code is 200", function () {
  pm.response.to.have.status(200);
});


pm.test("Validate that the 'id' is a non-negative integer", function () {
    const responseData = pm.response.json();
    
    pm.expect(responseData.id).to.exist;
    pm.expect(responseData.id).to.be.a('number');
    pm.expect(responseData.id).to.be.greaterThan(-1);
});

pm.test("Validate that the temperature sensor reading is a non-negative number", function () {
  const responseData = pm.response.json();
  
  pm.expect(responseData.temp_sensor).to.be.a('number').and.to.be.at.least(0);
});

pm.test("Validate that the humidity sensor reading is a non-negative number", function () {
  const responseData = pm.response.json();
  
  pm.expect(responseData.humidity_sensor).to.be.a('number').and.to.be.at.least(0);
});
```
## ModelAPI-Server

### `/predict` (Post)

```javascript
pm.test("Response status code is 200", function () {
  pm.response.to.have.status(200);
});


pm.test("Response content type is text/html", function () {
    pm.expect(pm.response.headers.get("Content-Type")).to.include("text/html");
});


pm.test("Response body is an array with at least one element", function () {
    const responseData = pm.response.json();
    
    pm.expect(responseData).to.be.an('array').that.is.not.empty;
});


pm.test("Verify the 'id' field is a non-negative integer", function () {
    const responseData = pm.response.json();
    
    pm.expect(responseData).to.be.an('array');
    
    responseData.forEach(function (data) {
        pm.expect(data.id).to.be.a('number').and.to.be.at.least(0);
    });
});
```