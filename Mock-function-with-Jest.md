```js
it('Should call router when edit is clicked', async () => {
    expect.assertions(1)
    //Set up
    //Creates a mock to pass to the modal component    
    const selectedItem = { "Id": 1 }; 
    const onEditPath = '/resource/edit/';
    const mocks = {
      $router: {
        push: jest.fn()
      }
    }
    let wrapperOnEdit = mount(cut, {
      propsData: { selectedItem, onEditPath },
      mocks:mocks
    });
    //Action
    wrapperOnEdit.find('#editBtn').trigger('click');
    //Assert           
    expect(mocks.$router.push).toHaveBeenCalledWith("/resource/edit/"+selectedItem.Id);
  });
```