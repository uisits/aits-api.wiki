# AITS BASIC LEARNER

# Request
```php
use Uisits\AitsApi\Request\AitsBasicLearner;

AitsBasicLearner::get(uin: 'xxxxxxxxx', term:'xxxxxx')

```

> Note:
>
> UIN is 9 digit uin and term is 6 digit term code (ex. 420248)


# Response
```json
Uisits\AitsApi\Response\BasicLearner\BasicLearner {#1027 ▼ // routes/web.php:34
  #_additional: []
  #_dataContext: null
  +queryUIN: "650547906"
  +queryTermCode: "420248"
  +person: 
Uisits\AitsApi\Response
\
Person {#481 ▼
    #_additional: []
    #_dataContext: null
    +guid: "11202993"
    +pidm: "4916030"
    +uin: "650547906"
    +lastName: null
    +firstName: null
  }
  +studentRecord: 
Uisits\AitsApi\Response\BasicLearner
\
StudentRecord {#989 ▼
    #_additional: []
    #_dataContext: null
    +guid: "4656305"
    +pidm: "4916030"
    +campus: 
Uisits\AitsApi\Response\BasicLearner
\
Campus {#492 ▼
      #_additional: []
      #_dataContext: null
      +code: "400"
      +description: "Springfield"
    }
    +effectiveTerm: 
Uisits\AitsApi\Response\BasicLearner
\
EffectiveTerm {#686 ▼
      #_additional: []
      #_dataContext: null
      +code: "420248"
      +description: "Fall 2024 - Springfield"
    }
    +level1: 
Uisits\AitsApi\Response\BasicLearner
\
Level {#725 ▼
      #_additional: []
      #_dataContext: null
      +code: "4U"
      +description: "Undergrad - Springfield"
    }
    +studentType: 
Uisits\AitsApi\Response\BasicLearner
\
StudentType {#764 ▼
      #_additional: []
      #_dataContext: null
      +code: "T"
      +description: "Transfer (Undergraduate)"
    }
    +college1: 
Uisits\AitsApi\Response\BasicLearner
\
College {#803 ▼
      #_additional: []
      #_dataContext: null
      +code: "PE"
      +description: "Business and Management"
    }
    +department1: 
Uisits\AitsApi\Response\BasicLearner
\
Department {#842 ▼
      #_additional: []
      #_dataContext: null
      +code: "4675"
      +description: "Accounting, Econ, and Finance"
    }
    +major1: 
Uisits\AitsApi\Response\BasicLearner
\
Major {#868 ▼
      #_additional: []
      #_dataContext: null
      +code: "1000"
      +description: "Accounting"
      +majorInd: "Y"
    }
    +program1: 
Uisits\AitsApi\Response\BasicLearner
\
Program {#924 ▼
      #_additional: []
      #_dataContext: null
      +code: "40PE1000BA"
      +description: "BA:Accounting -UIS"
    }
    +catalogTerm1: 
Uisits\AitsApi\Response\BasicLearner
\
CatalogTerm {#963 ▼
      #_additional: []
      #_dataContext: null
      +code: "420248"
      +description: "Fall 2024 - Springfield"
    }
    +expectedGradDate: "2031-12-15"
    +degree1: 
Uisits\AitsApi\Response\BasicLearner
\
Degree {#1002 ▼
      #_additional: []
      #_dataContext: null
      +code: "BA"
      +description: "Bachelor of Arts"
    }
  }
  +studentClass: 
Uisits\AitsApi\Response\BasicLearner
\
StudentClass {#1038 ▼
    #_additional: []
    #_dataContext: null
    +code: "2"
    +description: "Sophomore"
  }
}
```