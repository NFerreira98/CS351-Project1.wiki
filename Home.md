Welcome to Guard Gear!

## CSS Used
 For this project, a majority of the CSS that was used came with the bootstrap-4.4.1.css file. Some CSS that was used all across the site was the navbar at the top of the screen. The navbar is consistent across the entirety of the website. It uses CSS to align the company logo to the left side of the navbar along with the website title. It is also used to align the different links(home, shop all, categories) to be spaced out a little bit from the logo and name. It is used to keep the account link/image and cart link/image aligned to the end of the right side of the space. On mobile devices, the CSS allows the navbar to responsively adapt to the smaller resolution and provides the user with a dropdown icon to access the different links around the site.

### home.html
 The CSS in this file was used with the carousel to fit the images of the products inside a container that rotates out the images with the help of the carousel-items class. The cards, which were templates, were organized using bootstrap CSS with the card class and spacing classes such as p-4. The CSS also organizes the text about the website into an unordered list to keep it easy for the viewer to read and understand the company. Lastly, CSS is used on the container at the bottom of the page to organize links regarding company support.

### createAccount.html
 For this page, the CSS was used to organize the fields in the form in a neat manner. The fields were placed in div rows to line everything up appropriately. It was also used to make different parts of the form easy to understand without being intrusive such as the green/red boxes to signify whether input was valid or not. Additionally, certain text was given the text-danger class to signify the important/required fields.

### account.html
 This was similar to the createAccount file except there are less fields and the user is provided with a red message when inputting an incorrect login that was hidden through CSS. 

### shop.html
 On this page, the CSS was mainly only used for organizing the cards in a neat pattern for easy viewing by the reader. This was done by placing the product cards inside of columns and rows to keep everything lined up.

###individualProduct.html
 The CSS on these pages was similar to that of shop.html as they used the same cards. The main difference is the individual product of each page is given its own container to display key components such as an image of the product, the product id in small text as it may be unimportant to the user, a description in neutral colored/sized text, and then the related products are organized similarly to the shop page at the bottom. 

## JavaScript Used 
 The main JavaScript in this project was used for validating the createAccount form fields. An eventListener was added to the DOM of this page which responds when the user clicks submit. It checks each field to make sure they meet certain criteria such as having a username greater than or equal 4 characters, password greater than or equal 7 characters and including a number, and making sure they re-enter the same password in the next field. The other fields are optional so they are not handled. It also checks to make sure a valid email address is provided, that is, it has characters before the '@' symbol and characters after that represent the domain name. Another function was made which makes the user's password visible as it is hidden with CSS until the user selects the checkbox to make it visible. One more use of JavaScript in this website is with the individual product pages. An eventListener is added for when the user clicks the plus or minus buttons which then adds or subtracts a value in the text box respectively.



![JavaScriptImage](https://github.com/NFerreira98/CS351-Project1/assets/142639216/4e70b657-97fa-4871-ae88-edd41a04711d)
![JavaScriptImage2](https://github.com/NFerreira98/CS351-Project1/assets/142639216/fa0fa684-63f1-458c-b452-126d7093ff32)

