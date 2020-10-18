## FooCart Callback

For get access to FooCart API please use FooCart Callback that could be defined as:

```html
<script>
  window.__foocartCallback = function(cart) {
    // Add new item
    cart.addItem({
       id: '10',
       name: 'Foo',
       price: 10
    });
  };
</script>
```

then you can use API Methods for Add, Remove items from the cart.

## FooCart API Methods

| Method                           | Arguments                                                                                                                | Returns     | Meaning                                                                                                                                         |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| addItem(item)                    | item: {    id: string \| number,    name: string,    url: string,    count: number,    image: string,    price: number } | Item        | Add item to cart. If item with the same ID is exists - then we just increase count of this item.                                                |
| addItemCount(itemId, count=1)    | itemId: string \| number count: number                                                                                   | -           | Add item count that already exists in cart. If item with ID is not present in cart - it will do nothing.                                        |
| removeItem(itemId)               | itemId: string \| number                                                                                                 | -           | Remove item by ID. If item is not present in cart - it will do nothing.                                                                         |
| removeItemCount(itemId, count=1) | itemId: string \| number count: number                                                                                   | -           | Remove item count by ID. If item count is less than zero - it will set count to 1. If item with ID is not present in cart - it will do nothing. |
| removeAllItems()                 | -                                                                                                                        | -           | Remove all items. Cart became empty.                                                                                                            |
| getItems()                       | -                                                                                                                        | Array<Item> | Just return array of items.                                                                                                                     |
| setSection(sectionId)            | sectionId: enum(button, cart, order, complete)                                                                           | -           | Display specific cart section.                                                                                                                  |
| getTotalPrice()                  | -                                                                                                                        | number      | Just return total price of all items.                                                                                                           |