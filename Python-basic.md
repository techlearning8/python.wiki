Format specifier
***

%d: to denote decimal `
`e.g: my_height=181 `
`print"He's %d cm tall."%my_height`
 %s: to denote string`
`e.g: my_name='Bal Mukund'`
`print "Let's talk about %s" %my_name`

For multiple variable ,please add all variables inside parenthesis separated by comma
e.g: print"He's %d cm tall,which is around %d inch tall" %(height,height_inch)
Output: He's 181 cm tall,which is around 71 inch tall


### Some more format characters:


* *d	Signed integer decimal.	
* *i	Signed integer decimal.	
* *o	Unsigned octal.	(1)
* *u	Unsigned decimal.	
* *x	Unsigned hexadecimal (lowercase).	
* *X	Unsigned hexadecimal (uppercase).	
* *e	Floating point exponential format (lowercase).	
* *E	Floating point exponential format (uppercase).	
* *f	Floating point decimal format.	
* *F	Floating point decimal format.	
* *g	Same as "e" if exponent is greater than -4 or less than precision, "f" otherwise.	
* *G	Same as "E" if exponent is greater than -4 or less than precision, "F" otherwise.	
* *c	Single character (accepts integer or single character string).	
* *r	String (converts any python object using repr()).	
* *s	String (converts any python object using str()).	
* *%	No argument is converted, results in a "%" character in the result.



***
### Python Object Oriented COncept

While crating class, create constructor. Constructor has first parameter as self(reference currect object similar to this keyword)
e.g:
`class Person:
  def _init_(self,first):
     self.first=first;

`


***
### Creating sqlite database:
1. Download sqlite binary 
1. Unzip it,create sqlite folder in C drive and keep executable in directory
1. Login to command prompt and move to sqlite directory by : cd \sqlite
1. Type command : sqlite3 test.db
1. Observe sqlite database is created
1. To check type .databases and hot enter


***
### Create table:
import sqlite3 as db
conn=db.connect('test.db')
cursor=conn.cursor()
cursor.execute("create table films(title text,year text,director text)")
print("table created")


***
### Insert Data:
