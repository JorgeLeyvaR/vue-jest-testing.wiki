**We import the eventBus on the test file**
```js
import eventBus from "../../VueApp/Common/event-bus.js";
```

```js
 it("should display No record found on NoRecordFound event",()=>{
      //Set up   
      const wrapper = mount(cut); 
      //Action
      eventBus.$emit("NoRecordFound");

      // assert event has been emitted
      expect(wrapper.html()).toContain('No record found');
    });
```