### Utilities methods in setup-jest.js 

***

**Setting user session**
```js
export function setSessionsStorage (user) {
    Object.defineProperty(window, 'localStorage', { value: localStorageMock })
    window.localStorage.setItem('user', JSON.stringify({
        type: user
    }))
}
```

