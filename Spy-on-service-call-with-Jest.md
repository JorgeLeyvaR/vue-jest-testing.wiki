**First we import the service on our test file**
```js
import MyService from "../../App/Services/MyService";
```
```js
it('should call service create promotion when in valid state', () => {
      //Set up 
      const item = {};
      item.Id = "1";
      //Create spy on the function to test
      const spyOnCreate = jest.spyOn(MyService, 'CreateResource');
      const wrapperOnCreate = mount(cut, {
        propsData: { item }
      });
      //Action
      wrapperOnCreate.find("#saveBtn").trigger("click");
      //Assert      
      expect(spyOnCreate).toHaveBeenCalledWith(item);
    });
```