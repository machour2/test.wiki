1. Make a branch for your feature or bug fix
2. Work your magic! 
3. Make sure tests are still okay by running `yarn test`
4. Test your changes on the simulator of your choice
5. If possible, run the app on an [actual device](https://facebook.github.io/react-native/docs/running-on-device.html) as well to test your feature/fix.
6. Add yourself to the [contributor's list](https://github.com/gitpoint/git-point/blob/master/CONTRIBUTORS.md) by doing `yarn contributors:add`
7. Commit your changes in the branch, following the [Angular commit conventions](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines)
> [Commitizen](https://github.com/commitizen/cz-cli) works with this repo. You can install the CLI globally (`yarn global add commitizen`) where you can then create formatted commit messages with `git cz` by filling out a few required fields
8. Push your branch to your fork
9. Create a pull request from your branch to `master` on the `gitpoint/git-point` repo using the provided template.
10. Have your branch get merged in! :star2:

> The `CLIENT_ID` and `CLIENT_SECRET` in `api/index.js` are for development purposes and do not represent the actual application keys. Feel free to use them or use a new set of keys by creating an [OAuth application]