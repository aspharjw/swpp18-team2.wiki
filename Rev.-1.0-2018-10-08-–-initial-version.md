# MoiSha: Requirements and Specification
## 0. Document Information
   **MoiSha**<br/>
   **Requirement and Specification Document**<br/>
   **03/10/2018, version 1.0**<br/>

## 1. Project Abstract

As modern society progresses and becomes personalized accordingly, people increasingly feel that they are disconnected from others, and thus feel alienated. This is no exception in SNU campus. As more students try to take a minor or a double major, a common phenomenon inside the classroom is that students are struggling alone. 

MoiSha, a Korean abbreviation for “Let’s gather up, SNU!” is our new service that can help alienated people by connecting them. In a world where information is so plentiful, the easiest way to get desired information is through interacting with people with similar interests. MoiSha presents SNU students with a system where anyone can effectively broadcast an interest. Within an ‘interest page’, users can share information through posting and collaborate through live chat, thus allowing them to form a hobby club or a study group, etc.

## 2. Document Revision History

	Rev. 1.0 2018-10-08 – initial version

## 3. Target Customer

Our main customer base will be SNU students. Limiting the client base to SNU students is our first effort to gather people who might share interests. In other words, all users of MoiSha share a common interest of ‘attending Seoul National University’. Through MoiSha service, these students can further narrow down their interests and meet those people around them. 

## 4. Competitive Landscape

Currently, there are services such as Kakao Talk, Facebook, and SNUlife in the market. However, currently available “SNS” services are not solving the problem of the people sitting alone in classrooms. KakaoTalk or Facebook only tends to connect those who already know each other, while SNULife only forms a vast community of anonymous users. To be more specific, SNUlife hardly allows people to meet outside the online community because of the user anonymity. Its main functionality is restricted to collecting data and sharing thoughts.

MoiSha is different from other services in a way that it connects people they did not know before. The idea of ‘grouping by interest’ will attract people without much burden. Our vision is to make SNU campus a more interactive place, a place where students can freely make new social communities.

## 5. User Stories – First Iteration

**1)	Sign up and log in 1 (Verify e-mail address)**

Feature: E-mail address validity check.<br/>
Precondition: A user signs up with SNU e-mail address.<br/>
Scenario: User validate ID by SNU e-mail.<br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user signs up with SNU address.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user checks user’s own SNU mail and clicks ID validate links sent from Moisha.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the user can log in with his sign-up information.<br/>

**2)	Sign up and log in 2 (First login with interest selection)**

Feature: Interest selection page for a user who logs in for the first time in Moisha. <br/>
Precondition: User logs in to Moisha for the first time.<br/>
Scenario: User selects interests to subscribe.<br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user log in Moisha for the first time, and the user selects interests from the bulletin board.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user finishes his selection and clicks ‘add’ button.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then**the user subscribes the selected interests.<br/>

**3)	Interest overall 1 (Add new interest by search)**

Feature: User adds new interest.<br/>
Precondition: User logged in and select search menu on the top side of the page.<br/>
Scenario: User find a bulletin board.<br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user clicks search and type some words.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** appropriate interests appear as bulletin board shape.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks some interests and clicks ‘add’ button.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** selected interest added to the user’s interest.<br/>

**4)	Interest overall 2 (Remove interest)**

Feature: Remove interest<br/>
Precondition: User is logged in, and moves the mouse cursor to interest box. <br/>
Scenario: User clicks to remove an interest among the interest boxes.<br/>
Acceptance test: <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user with a list of selected interests’ boxes on the left side of the page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user moves the cursor to one of the interest boxes and clicks small x button.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the selected interest removed form interest lists.<br/>

**5)	Main feed 1 (Check ‘highlight articles’ from user’s interest pages)**

Feature: Highlight articles in the main feed<br/>
Precondition: User is subscribed to ‘swpp’ and ‘cse-dept’.<br/>
Scenario: User watches the main feed. <br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user is logged in.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** is in the main page or clicks the ‘main feed’<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the user can see the ‘highlight articles’, which are filtered by high viewing or thumps-up and reveals only brief information.<br/>

**6)	Main feed 2 (See detail from a highlight article)**

Feature: See details from a highlight article. <br/>
Precondition: User watches highlight articles from the main feed.<br/>
Scenario: User clicks on one of ‘highlight articles’.<br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user is logged in and sees the main page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks one of the highlight articles.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the user can see the detailed information of the article. <br/>

**7)	Interest page 1 (Move to one of interest page)**

Feature: User visits one of user’s own interest page.<br/>
Precondition: User has selected interests that appear on the left menu.<br/>
Scenario: User clicks on the interest box that appears on the left menu.<br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user in Main or Interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks one of the interest boxes.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the interest page that user chose shows up.<br/>

**8)	Interest page 2 (Article filter)**

Feature: Articled filtered by labels.<br/>
Precondition: User writes an article with labels (similar to hashtag).<br/>
Scenario: click on label buttons in the feed page.<br/>
Acceptance tests:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user is logged in, and watch ‘feeds’ of an interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks any label or searches a keyword to filter ‘feeds’.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** only the feeds that correspond to the filters are shown. Double filtering is possible.<br/>

**9)	Interest page 3 (Member Check)**

Feature: Check users who subscribe the interest.<br/>
Precondition: User is logged in, and visit one of the interest pages.<br/>
Scenario: The user check members of an interest page.<br/>
Acceptance tests:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user is logged in and visits interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks ‘members’ link on the menu bar.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the interest page’s detail refreshes to the listing of the members.<br/>

**10)	  Interest page 4 (Write new article)**

Feature: Write a new article on interest page.<br/>
Precondition: User is subscribed to an interest page.<br/>
Scenario: User writes a new article as a member of an interest page.<br/>
Acceptance tests:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user is logged in and visits interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks on ‘new article’ button on the menu bar.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the interest page’s detail refreshes to writing a new article page and can submit with content and labels.<br/>

## 5. User Stories – Future Iterations

**1)	Interest overall 3 (Interest recommendation)**

Feature: New interest recommendation.<br/>
Precondition: User is logged in, and is staying in the main feed page.<br/>
Scenario: Recommend popular interest pages related to user’s interest category.<br/>
Acceptance test: <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user move to interest page, and the recommendations shows on the left side of the page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks the interest box.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the page moves to the selected interest page.<br/>

**2)	 Interest page 5 (Comment on articles)**

Feature: Comment on articles in interest page.<br/>
Precondition: User sees articles from interest pages he is subscribed to.<br/>
Scenario: User comments on articles in the feeds<br/>
Acceptance tests:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user is logged in and sees the feeds on a detail interest page or main feed.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks on ‘write comment’ button.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** a content filling box opens to submit a commentary.<br/>

**3)	Chatting page 1 (Open or close chat)**

Feature: Open or close interest chat, which exists per one interest. <br/>
Precondition: User is logged in, and the user has entered detail page of ‘interest’.<br/>
Scenario: Opening and closing the chat component in the right side.<br/>
Acceptance test: <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user entered one of user’s own interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks the ‘arrow sign’ on the right side of interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the chatting page toggles in or out the right-most column.<br/>
Exception: If the user is not logged in, or if the user did not open the chat in detail page, the chat component and an arrow button on the right side will not appear.<br/>

**4)	  Chatting page 2 (Keep chatting page open)**

Feature: Keep one interest page’s chat open.<br/>
Precondition: User is logged in and opens a chatting page in some interest page.<br/>
Scenario: User moves to another page, while old chatting page is still open.<br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** a user is logged in and opened a chatting page at some interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user moves to another interest page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the old chatting page is still exist.<br/>

**5)	  Chatting page 3 (Enter a new chatting page)**

Feature: Enter to new chatting page.<br/>
Precondition: User is logged in and opens an old chatting page.<br/>
Scenario: User refresh the old chatting page to another interest’s chatting page.<br/>
Acceptance test:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** the user logged in and opened a chatting page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the user moves to another interest page. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** the user clicks the ‘refresh chat’ button on the chatting page.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** the chatting page refreshes to the currently open interest page.<br/>

## 6. User Interface Requirement

### **1)	 Log in and request a password**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/login.png)
### **2)	Sign up**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/signup.png)
### **3)	Interest selection**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/interestselect.png)
### **4)	Exception: wrong log in information**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/wronglogin.png)
### **5)	Main feed page**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/%EC%82%AC%EC%A7%84%202018.%2010.%207.%20%EC%98%A4%ED%9B%84%2010%2043%2050.png)
### **6)	Chatting tool**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/%EC%82%AC%EC%A7%84%202018.%2010.%207.%20%EC%98%A4%ED%9B%84%2010%2044%2004.png)
### **7)	Interest page**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/%EC%82%AC%EC%A7%84%202018.%2010.%207.%20%EC%98%A4%ED%9B%84%2010%2044%2016.png)
### **8)	Write new article**
 ![](https://github.com/aspharjw/swpp18-team2/blob/master/images/%EC%82%AC%EC%A7%84%202018.%2010.%207.%20%EC%98%A4%ED%9B%84%2010%2044%2024.png)
### **9)	Interest page members**
![](https://github.com/aspharjw/swpp18-team2/blob/master/images/%EC%82%AC%EC%A7%84%202018.%2010.%207.%20%EC%98%A4%ED%9B%84%2010%2044%2032.png)