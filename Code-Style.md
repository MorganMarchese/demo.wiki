# Naming Style
Entity|Style
---|---
Classes|Pascal
Methods|lowerCamel
Variables|lowerCamel
Final Variables|UPPER


# Method Signatures

1. Method signatures should list each parameter on a separate line, indented within the method:

```Apex
  public static String methodName(
    Id recordId,
    List<SObject> sObjectList, // Optional Descriptor
    Set<String> stringSet,
    List<Id> idList // Optional Descriptor
  ) {
    // Do Something
  }
```

2. Simple One-Line Methods without Parameters should be placed on a single line
```Apex
  public Integer getRandomNumber() { return Math.random(); }
```

3. Properties with a single one-line function, or multiple empty functions, should be placed on a single line

```Apex
   public List<String> stringList { get; set; } // multiple empty functions
   public List<String> stringList { get { return privateString; } } // single one-line function
```

4. Properties with multiple simple functions should each be placed on their own, single line inside of the property
```Apex
  public List<String> stringList { // multiple simple functions
    get { return privateString; } // individual child function
    set { privateString = value; } // individual child function
  }
```
# SOQL/SOSL Queries

1. Query arguments like SELECT, FROM, WHERE, and LIMIT should always be in capital letters
2. Each field in the query should be listed on its own line, indented below the SELECT argument.
3. Sub-queries, wrapped in parenthesis (), should start with an opening parenthesis on its own line, followed by an indented SELECT argument on its own line, and then query fields on their own lines, indented from SELECT.
4. Queried fields should be grouped by their record/dot notation relationship. If you are querying for 4 fields on **ParentRecord**, and another 2 fields from **AnotherRecord** they should be listed together in the query.
```Apex
    SObject_Name__c record = [
      SELECT
        Id,
        Name,
        CurrencyIsoCode,
        FieldName__c,
        ParentRecord__r.FieldName__c, // Optional Descriptor
        ParentRecord__r.Another_Field__c, // Optional Descriptor
        AnotherRecord__r.FieldName__c, // Optional Descriptor
        AnotherRecord__r.Another_Field__c, // Optional Descriptor
        (
          SELECT
            Id,
            NumberField__c,
            StringField__c,
            SomeObjectRelationship__r.Name, // Optional Descriptor
            SomeObjectRelationship__r.FieldName__c // Optional Descriptor
          FROM ChildRelationshipName__r
        )
      FROM SObject_Name__c 
      WHERE Id = :recordId
    ];
```

# Loops

**Record List Loop:**
```Apex
  for(sObject record : recordList) {
    // do something
  }
```

**SOQL Query Loop:**
```Apex
  for(sObject record : [
    SELECT 
      Id,
      FieldName__c, // Optional Descriptor
      StringField__c, // Optional Descriptor
      Integer_Field__c,
      (
        SELECT 
          Id, 
          Name // Optional Descriptor
        FROM ChildRelationship__r 
        WHERE 
          FieldName__c = 'Value'
      )
    FROM sObject 
    WHERE 
      StringField__c = 'Something'
  ]) {
    // do something
  }
```

# Maps

If you plan on using data from a map, skip the map.containsKey(key) method and instead assign the map value to a variable using map.get(key). You can then check if the variable is null. This avoids a redundant check for the key in the map and also allows you to access all of the data in the variable without calling map.get(key).FieldName__c multiple times for each field. This saves CPU time and improves overall code performance and readability.

```Apex
  // Map of Accounts By Id
  Map<Id,Account> accountMap = new Map<Id, Account>([
    SELECT 
      Id,
      Name, // Optional Descriptor
      Phone 
    FROM Account
  ]);

  // Account object variable to be reused in a loop
  Account accountRecord;
  
  /* Example Loop: Since Trigger.new doesn't contain data 
  *  from parent objects, we will use the accountMap to get
  *  the account info for each Contact 
  */
  for(Contact record : Trigger.new) {
    /* Since .containsKey() and .get() both need to compare hashCode 
    *  and check if the key matches in the map, calling both of them 
    *  results in a double dip to CPU time for the same operation.
    *  Instead we just store the results of .get() and then check 
    *  if the result is null before working with the data
    */
    accountRecord = accountMap.get(record.AccountId);
    if(accountRecord != null) {
      someVar = accountRecord.Name;
      someOtherVar = accountRecord.Phone;
    }
  }
```