# Overview of the addItem function 


`function addItem(e) {
  e.preventDefault();
  const list_value = document.getElementById('listText').value;
  listArray.push(list_value);
  localStorage.setItem('items',JSON.stringify(listArray));
  addList(list_value);
}`

The function addItem, as the name suggests is used to add a new list item. It can be triggered to run due to either of the following two lines of code: 

`button.addEventListener("click",addItem);
`
or 

`for( prop of listArray){
  addList(prop);
}`.

When run due to the eventlistener being activated the purpose of the function is create a **NEW** list item. Whereas when it is run due to it being called in the for loop its purpose is to **Redisplay the saved list items**

This function may be edited into two sepereate functions. One to display the saved list items upon a fresh load of the application, and the other to add a new list item. 
