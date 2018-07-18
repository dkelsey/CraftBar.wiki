# QA Assessment
Backend automated unit tests.

There are 7 unit tests:
```
python3 manage.py test
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
.......
----------------------------------------------------------------------
Ran 7 tests in 0.441s

OK
Destroying test database for alias 'default'...
```

### 3 personas were identified:

* **The employee**:  needs to add, update and remove beers
* **Mobiles user (Sara)**: a user who will access the site on her mobile device
* **Desktop user (Edward)**: a user who will access the site on his desktop computer

# User Stories

_“As Edward, I want to view a simple list of beers I can try so that I can talk about them at the next craft beer club meeting.”_

_“As a Craft Bar employee, I want to view a list of beers and be able to add, remove and update entries and view details on a single beer so that i can keep the list up-to date.”_


# Acceptance Criteria
**Scenario 1:**<br>
Given that I am Edward<br>
And I need to review the list of beers <br>
When I go to the Craft Bar Website<br>
Then a list of beers is displayed.<br>

**Scenario 2:**<br>
Given that I am an employee<br>
And I need to remove a beer<br>
When I select the ‘delete’ button<br>
Then the selected beer is removed.v

**Scenario 3:**<br>
Given that I am an employee<br>
And I need to update a beer price<br>
When I enter a new price for a beer and I select the ‘update’ button<br>
Then the selected beer is updated and I see it has the new price.<br>

**Scenario 4:**<br>
Given that I am an employee<br>
And I need to add a beer <br>
When I enter new information for a beer and I select the ‘Add’ button<br>
Then the new beer is added and it will appear in the list of beers.<br>

# Test Cases:
----
#### 1. **An employee can add a beer.**

### Steps
1) Login with an employee account (is_staff == True)
2) Navigate to the beers endpoint
Input forms elements should be visible
3) Enter values for:
Name, Brewery, Beer_style, Price, description
4) Press the POST button
### Expected
The Beer is added to the list of beers
Any user will see the new beer in the beer list.
### Actual

----
#### 2. **An employee can update a beer.**
### Steps
1) Login with an employee account (is_staff == True)
2) Navigate to the beers endpoint
Input forms elements should be visible
3) Navigate to one of the beers
4) Change the price field
5) Press the ‘PUT’ button
### Expected
The Beer priced is updated to the new price.
Any user will see that beer in the beer list and when they navigate to that beer the detail will list the new price.
### Actual

----
#### 3. **An employee can remove a beer**
### Steps
1) Login with an employee account (is_staff == True)
2) Navigate to the beers endpoint
Input forms elements should be visible
3) Navigate to one of the beers in the list.
4) Press the DELETE button
### Expected
The Beer is deleted and no longer appears in the list of beers
Any user will no longer see the deleted beer in the beer list.
### Actual

----
#### 4. **An employee can list beers.**
### Steps
Login with an employee account (is_staff == True)
Navigate to the beers endpoint

### Expected
The list of all beers will be displayed.
Actual

----
#### 5. **A signed-in member of the site, who is not an employee, can not add a beer.**
### Steps
1) Login with an account that is not an employee (is_staff == False)
2) Navigate to the beers endpoint
### Expected
There are no input form elements
There is no ‘POST’ button 

### Actual

----
#### 6. **A signed-in member of the site, who is not an employee, can not update or remove a beer**
### Steps
1) Login with an account that is not an employee (is_staff == False)
2) Navigate to the beers endpoint
3) Navigate to one of the beers in the list.
### Expected
There are no form elements that allow the user to update the beer.
There is no PUT button
There is no DELETE button.
### Actual

----
#### 7. **A signed-in member of the site, who is not an employee, can list beers.**
### Steps
1) Login with an account that is not an employee (is_staff == False)
2) Navigate to the beers endpoint
### Expected
The list of all beers will be displayed.
### Actual

----
#### 8. **An anonymous, unauthenticated user of the site, can not add a beer.**
### Steps
1) If you are logged in, log out.
2) Navigate to the beers endpoint
### Expected
There are no input form elements
There is no ‘POST’ button 
### Actual

----
#### 9. **An anonymous, unauthenticated user of the site, can not update or remove a beer**
### Steps
1) If you are logged in, log out.
2) Navigate to the beers endpoint
3) Navigate to one of the beers in the list.
### Expected
The beer details are listed.
There are no form elements, below the beer details, that allow the user to update the beer.
There is no PUT button
There is no DELETE button.
### Actual

----
#### 10. **An anonymous, unauthenticated user of the site, can list beers.**
### Steps
1) If you are logged in, log out.
2) Navigate to the beers endpoint
### Expected
The list of all beers will be displayed.
There are no form elements, below the beer list, that allow the user to add new beer.
There is no POST button
There is no DELETE button.
### Actual



