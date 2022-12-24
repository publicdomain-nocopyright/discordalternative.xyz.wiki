
![Screenshot (162)](https://user-images.githubusercontent.com/21064622/209433609-cd67b012-0a62-4ca4-be54-e6950c3ba5ca.png)



```    grid-template-columns: auto auto auto;
	
	repeat(auto-fit, minmax(max-content, 1fr))
	
	grid-template-columns: repeat(auto-fit, minmax(min-content, max-content));
	
	repeat(auto-fill, minmax(min-content, 387px));
	
	repeat(auto-fill, minmax(min-content, 505px))
	
	
	remove display flex from the main element tag or remove align-items: center;
	
	grid-template-columns:repeat(auto-fit, minmax(min-content, 400px));
	justify-content: center;
	
	Add align-self to the first P
	The footer does not require align-self, since it is only text and it is centered
	
	
	    grid-template-columns: fit-content(400px);
		
		
		
		
		
		
		grid-auto-flow: column;
		grid-template-columns: repeat(2, 1fr);

    grid-auto-columns: min-content;

			
```

![image](https://user-images.githubusercontent.com/21064622/209439546-a0c6ac5c-43e8-4544-b3a0-57d75b2b0719.png)
```



    display: flex;
    /* grid-auto-columns: max-content; */
    /* grid-auto-flow: column; */
    flex-wrap: wrap;
    justify-content: center;
```