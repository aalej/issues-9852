# Repro for issue 9852

## Versions

firebase-tools: v15.6.0

## Steps to reproduce

1. Run `firebase emulators:start --project demo-project`
2. Go to `dataconnect/example/mutations.gql`, then run the `TestInsert` mutation
   - Mutation Fails
     <img src="./images/emulator_TestInsert_err.png"/>

3. The same mutation ran on production works fine
   - Schema
     <img src="./images/production_schema.png"/>
   - Mutation
     <img src="./images/production_TestInsert_ok.png"/>
