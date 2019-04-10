**In this case we need a mount instead of a shollowMount because the btn is a vuetify component, so it needs to be render**
```js
<v-btn id="saveBtn" :disabled="!valid" color="primary" @click="Save()" depressed>
       Save
</v-btn>
```
```js
  it('should change to invalid state when save with empty item', () => {
      const item = {};
      const wrapperOnCreate = mount(cut, {
        propsData: { item }
      });
      wrapperOnCreate.find("#saveBtn").trigger("click");

      expect(wrapperOnCreate.find("#saveBtn").props().disabled).toBe(true)

    });
```