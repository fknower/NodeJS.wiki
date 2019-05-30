Welcome to the NodeJS wiki!

const mongodb = require('mongodb')
const MongoClient = mongodb.MongoClient

// information required for a connection, the socket and database name
const connectionURL = 'mongodb://127.0.0.1:27017'
const databaseName = 'task-manager'

// establish a connection
MongoClient.connect(connectionURL,{useNewUrlParser: true}, (error, client) => {
    if(error){
        return console.log('unable to connect to database')
    }

    const db = client.db(databaseName)

    db.collection('users').insertOne({
    name: 'franco',
    age: 40
    })
})