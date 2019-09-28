# mocha

## Run with:

    yarn test

## Run specific tests:

    yarn test -g 'test name'

This will 'grep' for 'test name' and run all tests that match.

## Show failing tests only:

    yarn test -R min
    yarn test --reporter min # equivalent

## Watch (automatically re-run tests when files change):

    yarn test -w
