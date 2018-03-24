- UI error: `Cannot read property cancel of undefined`
  - Only occurs in production
  - This is a fix that works:
    - https://github.com/react-boilerplate/react-boilerplate/issues/2021

- passing cookie from front end requires
  - `credentials: 'include'`
  - `withCredentials: true` did not work for me
  - credit to: https://github.com/github/fetch/issues/349

- Views were not changing on route change:
  - wrap App with `export const AppContainer =  withRouter(connect(state, props)(App));` 
    - from:https://reacttraining.com/react-router/web/guides/redux-integration
  - alternate (not recommended) solution:
    - https://github.com/reactjs/react-redux/blob/master/docs/troubleshooting.md#my-views-arent-updating-when-something-changes-outside-of-redux
    - crucial element is `const withConnect = connect(mapStateToProps, mapDispatchToProps, null, {pure: false});`
      - `null, {pure: false}` was added to connect
