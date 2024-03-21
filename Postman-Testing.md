## Table of Contents

- [Postman Tests](#postman-tests)
  - [Official Documentation](#official-documentation)
- [How to run a Postman collection](#how-to-run-a-postman-collection)
  - [Download Postman](#download-postman)
  - [Running Tests in CLI](#running-tests-in-cli)
- [Creating Tests in Postman](#creating-tests-in-postman)
  - [Creating Tests/Collection](#creating-testscollection)
  - [Blanket Testing](#blanket-testing)
  - [Exporting Collections](#exporting-collections)

# Postman Tests

[Official Documentation](https://learning.postman.com/docs/introduction/overview/)

## How to run a Postman collection
[Download Postman](https://www.postman.com/downloads/).

Running the tests through the following methods will load all the necessary environment variables locally into your terminal shell. These values don't persist outside of your shell. These commands will run **all** tests.

### Running Tests in CLI

1. Install Newman through node `npm i newman`
2. Run `newman run path/to/collection.json`
    * Add Environment Variables with `--global-var <Variable>="<Value>"`

This will execute all tests in the given collection from the CLI.

## Creating Tests in Postman

> If developing multiple test collections consider leveraging your environment variables through an [.envrc](https://github.com/bcgov/gwells/blob/release/tests/api-tests/.envrc) and calling your scripts by [creating](https://github.com/bcgov/gwells/blob/release/tests/api-tests/local_aquifers.sh) [a](https://github.com/bcgov/gwells/blob/release/tests/api-tests/local_registries.sh) [bash](https://github.com/bcgov/gwells/blob/release/tests/api-tests/local_submissions.sh) [script](https://github.com/bcgov/gwells/blob/release/tests/api-tests/local_wells_search.sh). If you are running multiple test files, consolidate them with a [dedicated bash script](https://github.com/bcgov/gwells/blob/release/tests/api-tests/local_run_all.sh)!

> When creating a Bash script run `chmod 755 filename.sh` So you can run the script.

### Creating Tests/Collection

1. New collections can be created by selecting `New` in the top left column of your postman application, afterwards select collection
1. In the context menu (right-click) of your new collection, select `Add Request`
1. Select your HTTP Method, and the designated URL. You can setup Environment variables to use in your URL's and tests. They're used with `{{ var }}` syntax.


```js
var jsonData = pm.response.json() // 1

pm.test("Status code is 200", function () { // 2
    pm.expect(pm.response.code).to.equal(200); // 3
})

pm.test("Response schema matches", () => {
    const schema = { // 4
        "type": "object",
        "properties": {
            "count": {"type": "number"},
            "next": {"type": ["string", "null"]}, // 5
            "previous": {"type": ["string", "null"]},
            "offset": {"type": "number"},
            "results": {"type": "array"}
        }
    }
    pm.expect(pm.response.json()).to.be.jsonSchema(schema) // 6
})

```
[*Example Script*]

Breaking down the sample script, there is some postman syntax to look at

1. `pm.response.json()` Takes the response object from the call, and parses it out as json
2. `pm.test(string, () => {})` This is your test declaration, all assertions go in the inner function 
3. `pm.expect(pm.response.code).to.equal(200)` This is a test assertion, in particular this is expecting the response code to be 200.
4. `const schema` This is variable defining a schema using json syntax
5. Here you can see the key `next` is expected to one of two possible types, `string` or `null`
6. This assertion checks that our response object is going to **contain all keys** listed in the schema variable, as well as check that the keys have the **correct type**.

#### Blanket Testing

Tests don't need to be applied to a single request either. You can apply tests to a sub folder or collection itself. Tests defined in folders or collections will be run alongside every test in that set! 

To do this, Simple click on the `folder` **or** `collection`, then select the `test` tab and apply them there.

> If a test was written for the `Codes` folder, All requests contained within would be tested using that defined test, this would not apply to anything outside of the `Codes` folder

![image](https://github.com/bcgov/Sustainment-Team/assets/62873746/6500b7d8-e471-4fd1-bc16-ba6d4e2fad69)

[**Example 1. Hierarchy of Requests**]

#### Environment variables used **IN** tests

In Postman you can set/edit/use Environment Variables through your scripts to create dynamically generated information. such an example could include. Creating a well and receiving the new well_tag_number in a response, then searching wells for your new well_tag_number to see that it populated correctly.

Here is some shortcuts for these commands

* Setting: `pm.environment.set("key", value);`
* Getting: `pm.environment.get("key");`

### Exporting Collections

To move your collection back into your repo, Simply right click the collection and hit 'export'. Move it back into your repository, it's as simple as that.

It's important to note that the exported filename is named after your Collection name. Be sure to rename it appropriately before committing it.

https://github.com/bcgov/Sustainment-Team/wiki/Postman-Testing

[**Example 1. Hierarchy of Requests**]