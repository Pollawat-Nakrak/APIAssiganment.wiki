### **API Document**

This is Section 3 : API assignment
The user must be able to :
1. View all items in the list
2. View a single task in the list
3. Add a task to the list
4. Edit existing task
5. Set the task status
6. Delete a task from the list

What is API ?

API = Application Programming Interface
Allows software programs to communicate with each other.

Web APIs
Most commonly is Restful and SOAP But in this Project we use Restful

Required for Develop
1. spring tool suite (https://spring.io/tools)
2. GIT 
3. Postman (For Test API)

**# Step how to set up API**

1. Create Modal (Objects)

![](https://www.picz.in.th/images/2018/08/30/f992uZ.png)

![](https://www.picz.in.th/images/2018/08/30/f91KWD.png)

2. Create a Controller

![](https://www.picz.in.th/images/2018/08/30/f9gkyD.png)

![](https://www.picz.in.th/images/2018/08/30/f9g1Bf.png)

3. Create Service

![](https://www.picz.in.th/images/2018/08/30/f9gic8.png)

![](https://www.picz.in.th/images/2018/08/30/f9gUTu.png)

4. Edit Class Main for Run Project

![](https://www.picz.in.th/images/2018/08/30/f9g8Hg.png)

![](https://www.picz.in.th/images/2018/08/30/f9gVSW.png)

**# How to Test**

1. Click Run Projects

![](https://www.picz.in.th/images/2018/08/30/f9U4Kl.png)

1.1 This is Local Host

![](https://www.picz.in.th/images/2018/08/30/f9i61R.png)

2. Open Postman

![](https://www.picz.in.th/images/2018/08/30/f9inA0.png)

3. Fill local host For test (Example This case is : http://localhost:8080/todos)

![](https://www.picz.in.th/images/2018/08/30/f9iHkZ.png)

4. View all items in the list

4.1 Call Method get and fill localhost for Request all items And Click send   //View All list 
![](https://www.picz.in.th/images/2018/08/30/f9xACz.png)

4.2 Result
![](https://www.picz.in.th/images/2018/08/30/f9xPF8.png)

5. View a single task in list 

5.1 Call Method Get and fill localhost for Request single task and you need to know id for call (Example this case :  id= 1) And Click send
![](https://www.img.in.th/images/67b1904dd02c7c6e8d63ef3c39b18b7f.png)
5.2 Result
![](https://www.img.in.th/images/2a70f1b6d4fb178272e709822d3b722a.png)

6 Add task

6.1 Call Method Post and fill localhost and Fill Key , Value in menu Headers
![](https://www.img.in.th/images/b29d68704f93b3d03384cc2c0169161a.png)

6.2 Click body , select raw and add data  And Click send
![](https://www.img.in.th/images/1f3db9c302e168b812a341d8d9dca7b9.png)
6.3  Change to method Get
![](https://www.img.in.th/images/a52c85770a70ac3617ce1467ea2c454f.png)
6.4 Result 
![](https://www.img.in.th/images/1c928eb6d2383b75d3344bb3ffa24e40.png)

7 Edit&Set task

7.1 Call Method Put and fill localhost And you need to know id for call (Example this case :  id= 3)
![](https://www.img.in.th/images/b2766d2eea39a01e3d3ef2d114925e66.png)
7.2  Fill localhost and fill Key , Value in menu Headers
![](https://www.img.in.th/images/4698129f4f0445b1e8d042378e1b03f6.png)
7.3 Edit and Set (Example this case = "pending" to "Done" And click send
![](https://www.img.in.th/images/7fd8927a33792787846170e2e259d3b2.png)
7.4 Change to method Get
![](https://www.img.in.th/images/e9eb66827fed661edfa8c7a44e617e9f.png)
7.5 Result
![](https://www.img.in.th/images/c4f8c8ba85577508bcf022f4f968d109.png)

8 Delete task

8.1 Call Method Delete and fill localhost And you need to know id for delete (Example this case :  id= 3) And click send
![](https://www.img.in.th/images/627a48217a77f563f18b36e7d3f53982.png)
8.2 Change to method Get
![](https://www.img.in.th/images/99da32663a471e1b459b7057df087680.png)
8.3 Result (Not found id=3)
![](https://www.img.in.th/images/3c56bb6b08df442f94f166094c08e3c5.png)