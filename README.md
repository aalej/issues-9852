# Repro for issue 9852

## Versions

firebase-tools: v15.5.1

## Steps to reproduce

1. Run `firebase emulators:start --project demo-project`
2. Go to `dataconnect/example/mutations.gql`, then run the `InsertExerciseRecord` with the ff data:

```json
{
  "data": "some data"
}
```

<img src="./images/someTable_insert.png"/>
