sqli- a web security vulnerability that allows an atttacker to interfere with the queries that an application makes to its database.
common sqli
--retrieving hidden data
info: -- is a comment indicator in SQL. ie after that rest of the query is interpreted as  a comment.
    SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
    the above query returns all items as 1=1 always.
--Subverting application logic
   SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
   |
   |__>ignores the password field due to -- and returns the user details whose username is administrator
--Retrieving data from toher db tables
  can us eunion keyword to execute an additional select query and append results to the original query
--Blind SQL inhection vulnerabilities
--Second Order sql injection
        no problem while inserting the user input into the db but a diff query uses the inserted data
        ![alt text](image.png)
        ![alt text](image-1.png)
