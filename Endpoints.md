# API Endpoints in the Flask App

## 1. 

<Description>

**URL**  
`/` 

 **Method:**
`POST`
  
**URL Params**
None

**Required:**
POST request only on this API Endpoint

**Data Params**
``

**Success Response:**
Code: 200 
Content: `{'success': True, 'message': ''}`

**Failure Response:**
None

**Error Response:**
Code: 401 UNAUTHORIZED 
Content: `{ error : "" }`

**Sample Call:**

```javascript
  $.ajax({
    url: "/",
    dataType: "json",
    data: JSON.stringify({ '':''}),
    type : "POST",
    success : function(r) {
      console.log(r);
    }
  });
```