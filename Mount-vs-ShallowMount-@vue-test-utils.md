```js 
import { shallowMount, RouterLinkStub, mount } from '@vue/test-utils'
```
```js
const wrapper = mount(cut, {
      propsData: { item },
      stubs: {
        RouterLink: RouterLinkStub
      }
    });
```
Like mount, it creates a Wrapper that contains the mounted and rendered Vue component, but with stubbed child components.
```js
const wrapper = shallowMount(cut, {
      propsData: { item },
      stubs: {
        RouterLink: RouterLinkStub
      }
    });
```