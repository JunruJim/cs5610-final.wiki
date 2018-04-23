## the user to user relations and how to test them

1. **Admin**

   ***control other users***: login as admin/admin

2. **Owner**

   ***own restaurants which can be viewed by other users***: login as alice/alice

3. **Customer**

   ***leave message under restaurants, faqs and blogs which can be viewed by other users***: login as bob/bob

4. **Professional**

   ***own blogs which can be viewed by other users***: login as charlie/charlie

5. **Support**

   ***manipulate faqs which can be viewed by other users***: login as dan/dan

6. **Anonymous**

   ***can view objects created by other users***: do not login

## the user to domain relations and how to test them

Test them by login as the specific type of user (described above)

**All users** (including anonymous)

​	1) can search restaurant and view search result

​	2) can view restaurant page

​	3) can view blog page

​	4) can view faqs

1. **Admin** can do most of the CRUD operations.

2. **Owner**

   1) can create restaurant from scratch

   2) can update/delete restaurants created by himself/herself

   3) can create plain reviews under a blog

   4) can create faqs

3. **Customer**

   1) can create reviews object under restaurant

   2) can create plain reviews under a blog

   3) can create faqs

4. **Professional** bloggers

   1) can manipulate professional blog which contains images, rating and text contents

   2) can create plain reviews under a blog

   3) can create faqs

5. **Support** staffs

   1) can manipulate faq

6. **Anonymous** do not have special operations