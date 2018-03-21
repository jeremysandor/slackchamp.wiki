- UI error: `Cannot read property cancel of undefined`
  - Only occurs in production
  - This is a fix that works:
    - https://github.com/react-boilerplate/react-boilerplate/issues/2021

- passing cookie from front end requires
  - `credentials: 'include'`
  - `withCredentials: true` did not work for me
  - credit to: https://github.com/github/fetch/issues/349