> Visual Database editor for MySQL Database.<br>
* http://creately.com/diagram-type/database-design

# Tables
> **===============================================**<br/>
> **USERS**<br/><br/>
> **Fields:**
> * ID<br/>
> * NICKNAME<br/>
> * PASSWORD<br/>
> * EMAIL_ID<br/>
> * CREATION_DATE<br/>

> **===============================================**<br/>
> **EMAILS**<br/><br/>
> **Fields:**
> * ID<br/>
> * EMAIL_ADDRESS<br/>

> **===============================================**<br/>
> **MAP**<br/><br/>
> **Fields:**
> * ID<br/>
> * COORD_X<br/>
> * COORD_Y<br/>
> * GEOGRAPHY<br/>
> * NATURAL_RESOURCE<br/>
> * BUILDING<br/>
> * UNIT<br/>

> **===============================================**<br/>
> **GEOGRAPHY**<br/><br/>
> **Fields:**
> * ID<br/>
> * TYPE<br/>

> **===============================================**<br/>
> **NATURAL_RESOURCES**<br/><br/>
> **Fields:**
> * ID<br/>
> * TYPE<br/>

> **===============================================**<br/>
> **NATURAL_RESOURCES_ATTRIBUTES**<br/><br/>
> **Fields:**
> * NATURAL_RESOURCE_ID<br/>
> * CAPACITY<br/>
> * YIELD_TIME<br/>
> * RENEWAL_TIME<br/>

> **===============================================**<br/>
> **BUILDINGS**<br/><br/>
> **Fields:**
> * ID<br/>
> * NAME<br/>
> * LEVEL<br/>
> * IMAGE<br/>
> * CAPACITY<br/>

> **===============================================**<br/>
> **BUILDING_REQUIREMENTS_FOR_BUILDING**<br/><br/>
> **Fields:**
> * BUILDING_ID<br/>
> * REQUIRED_BUILDING_ID<br/>

> **===============================================**<br/>
> **RESOURCE_REQUIREMENTS_FOR_BUILDING**<br/><br/>
> **Fields:**
> * BUILDING_ID<br/>
> * NATURAL_RESOURCE<br/>
> * QUANTITY<br/>

> **===============================================**<br/>
> **UNITS**<br/><br/>
> **Fields:**
> * ID<br/>
> * NAME<br/>

> **===============================================**<br/>
> **CREATE_REQUIREMENTS_FOR_UNITS**<br/><br/>
> **Fields:**
> * UNIT_ID<br/>
> * BUILDING_ID<br/>

> **===============================================**<br/>

