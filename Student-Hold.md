# Request

```php
use Uisits\AitsApi\Request\AitsStudentHold;

AitsStudentHold::get(uin:'xxxxxxxxx');

```


# Response
```php
Uisits\AitsApi\Response\StudentHold\StudentHold {#545 ▼ // routes/web.php:25
  #_additional: []
  #_dataContext: null
  +queryUIN: "650547906"
  +person: 
Uisits\AitsApi\Response
\
Person {#478 ▼
    #_additional: []
    #_dataContext: null
    +guid: "11202993"
    +pidm: "4916030"
    +uin: "650547906"
    +lastName: null
    +firstName: null
  }
  +hold: 
Uisits\AitsApi\Response\StudentHold
\
HoldCollection {#531 ▼
    #items: array:1 [▼
      0 => 
Uisits\AitsApi\Response\StudentHold
\
Hold {#727 ▼
        #_additional: []
        #_dataContext: null
        +guid: "3275620"
        +pidm: "4916030"
        +fromDate: "2024-10-09"
        +toDate: "2099-12-31"
        +holdType: 
Uisits\AitsApi\Response\StudentHold
\
HoldType {#638 ▶}
        +holdOrigin: 
Uisits\AitsApi\Response\StudentHold
\
HoldOrigin {#701 ▶}
        +holdReason: 
Uisits\AitsApi\Response\StudentHold
\
HoldReason {#740 ▶}
        +holdComment: "Email titleix@uis.edu"
        +user: "BBURB2"
        +releaseInd: "N"
        +activityDate: "2024-10-09"
      }
    ]
    #escapeWhenCastingToString: false
  }
}
```

# Helpers
- Check if student has a specific hold
```php
$studentHolds = AitsStudentHold::get(uin:'xxxxxxxxx');
$studentHolds->hold?->studentHasHold('holdCode'); // returns true if student has hold else false
```
