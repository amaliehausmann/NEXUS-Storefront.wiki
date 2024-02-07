# Landing Page
## CreateLoadingScreen
    Dependencies: Dom element to build in, loading graphics url.
    Create dom element for text.
    Create dom element for graphics.

## GetCategoryData
    Dependencies: API Url.
    Send request to API url.
    When data is received, convert to readable format
    Send readable data to ReceiveCategoryData

## ReceiveCategoryData
    Dependencies: Data
    If data is as expected:
    Send data to BuildCategoryCards    
    Else
    Send data to ErrorSystem

## ErrorSystem
    Dependencies: error data.
    console log error
    Send error code to DisplayError

## DisplayError
    Dependencies: Error Code.
    Create dom element for text.
    Display error code in dom element for text

## BuildCategoryCards
    Dependencies: category data, dom element to build in.
    For each category:
    Create dom element for displaying category text.
    Create dom element for displaying category graphics.

## BuildCategorySection
    Dependencies: Category cards, dom element to build in.
    Append all category cards in dom element.

## GetProductData
    Dependencies: API Url.
    Send request to API url.
    When data is received, convert to readable format
    Send readable data to ReceiveProductData

## ReceiveProductData
    Dependencies: Data
    If data is as expected:
    Send data to BuildProductCards    
    Else
    Send data to ErrorSystem

## BuildFeaturedProductCards
    Dependencies: Product data, dom element to build in.
    For each product:
    Create dom element for displaying product text.
    Create dom element for displaying product price.
    Create dom element for displaying product stars.
    Create dom element for displaying product graphics.

## BuildFeaturedProductSection
    Dependencies: product cards, dom element to build in.
    Append all product cards in dom element.

## RemoveLoadingScreen
    Dependencies: Loading Screen.
    Remove Loading Screen from dom

## MenuInteraction
    Dependencies: user interaction
    When clicked call BuildMenu

## BuildMenu
    Dependencies: Category data, dom element to build in.
    Create dom element for navigation links
    Sort categories into different themes
    themes include:
    Electronics: smartphones and laptops
    Beauty: Fragrances and skincare
    Groceries
    Home: Home Decoration, Furniture and Lighting
    Women's clothing: Tops, womens-dresses, womens-shoes, womens-watches, 
    womens-bags, womens-jewellery and sunglasses
    Men's clothing: Mens-shirts, mens-shoes and mens-watches
    Vehicles:  Automotive and motorcycle
    
## BasketInteraction
    Dependencies: User interaction.
    When clicked call GetBasketData

## GetBasketData
    Dependencies: Local storage
    Send request for basket data from local storage
    When received convert to readable format
    Send Data to ReceiveBasketData

## ReceiveBasketData
    Dependencies: Data
    If data is available:
    Send data to BuildBasketItem
    If error in data:
    Send data to ErrorSystem
    Else:
    Call BuildEmptyBasket

## BuildBasketItem
    Dependencies: Basket data, dom element to build in
    For each item:
    Create dom element for graphics
    Create dom element for text
    Create dom element for price
    Send item to BuildBasket

## BuildBasket
    Dependencies: Basket items, dom element to build in.
    Append all basket items in dom element







    


   
   