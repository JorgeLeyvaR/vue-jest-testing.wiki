**The find function can received any selector.**
```js
it('should be in valid state by default', () => {
      const item = {};
      const wrapperOnCreate = shallowMount(cut, {
        propsData: { item }
      });
      expect(wrapperOnCreate.find("#savePromotionBtn").props().disabled).toBe(false)

    });
```