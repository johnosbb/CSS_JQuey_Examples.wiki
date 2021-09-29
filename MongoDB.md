# MongoDB
## Basics
### Finding
* Find all users whose names correspond to JadeOSull and Claire  ==>  db.users.find({name: {$in: ["JadeOSull", "Claire"]} } )
* Find all users whose name is JadeOSull ==>  db.users.find( {name: "JadeOSull"} )
* Find all Cafes in Clare ==>  db.cafes.find({ 'location' : 'Clare' } )
* Find all cafes in collection ==> db.getCollection('cafes').find( {})
* Find review details that match a specific entry ==> db.getCollection('cafes').find( {"reviews.details" : "Oh What a great location and very helpful staff, will definately go back!"}).pretty()
* Find reviews that match a specific user_id ==> db.getCollection('cafes').find( {"reviews.user_id" : ObjectId("5f4bb4fe4c002f591094223b") }).pretty()
* Find just the names of users in the users collection ==>  db.users.find({}, {"name": 1 });
* Find just the ids of users in the users collection ==>  db.users.find({}, {"_id": 1 });
* Find just the name and password, but ignore _id ==> db.users.find({}, {"_id" : 0, "name": 1 , 'password' : 1} );
* Find all the field except image, including nested reviews ==> db.cafes.find({}, {"_id" : 0, "name": 1, "location" : 1, "address" : 1, "reviews" : 1 } );
* Find Jades Reviews ==> db.cafes.find({"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09") } ).pretty()
* How to find a specific Cafe ==> `db.cafes.find({ "name" : "Bean in Dingle" })` <br/>
* Find Jades reviews for a particular Cafe ==> db.cafes.find({"_id" : ObjectId("5f4e37634a8b7ac6b9c47f61") , "reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09") } ).pretty()
* Find the second array element that matches criteria ==> db.cafes.find({"reviews.1.user_name" : "Ally"})
* How to find a specific instance<br/>
`var moher = db.cafes.findOne({name: "Moher Cottage"})`<br/>
If we now type `moher` <br/>
`{`
	`"_id" : ObjectId("5f46bb2d4c002f5910942206"),`
	`"name" : "Moher Cottage",`
	`"location" : "Clare",`
	`"address" : "Cliffs of Moher, St Brigid's Well, Co. Clare, Ireland",`
	`"imagepath" : "static/images/1.jpg",`
	`"reviews" : [`
		`{`
			`"user_name" : "Jade",`
			`"details" : "Lovely coffee and very handsome staff!"`
		`}`
	`]`
`}`<br/>
* Find out if a user already has left a review <br/>
`db.getCollection('cafes').find(`
`{`
    `"_id" : ObjectId("5f50e51c444eb08c9055403a"),"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09")`
`}`
`)`
* Find a list of reviews for all Cafes for a given user <br/>
`db.getCollection('cafes').find(`
`{`
   `"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09")`
`}`
`)`<br/>

* Find reviews for a particular user in a particular Cafe, only returnening reviews field<br/>
`db.getCollection('cafes').find(`

    `{ `
        `"_id" : ObjectId("5f50e51c444eb08c9055403b"),`
        `"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09") },`
    `{ "reviews.details" : 1, "_id" : 0    }`
    
`)`

* Find out if a user already exists <br/>
`db.getCollection('users').find({`
    `"name" : "katie"`
    `})`

* Find Cafes with a word in the title <br/>
First create an index<br/>
** Create a search index<br/>
create an index on the name field<br/>
`   db.getCollection('cafes').createIndex(`
    `{ name: "text" } `
`)`
`db.cafes.find( { $text: { $search: "Cottage" } } )`
`db.cafes.find( { $text: { $search: "Cottage Ground"} } )`
`db.cafes.find( { $text: { $search: "Cottage ground", $caseSensitive: false } } )`
## Indexing
* Index all files in a collection for searching<br/>
`db.cafes.createIndex( { "$**": "text" } )`


* Find top 3 cafes<br/>
`db.cafes.aggregate([`
`{$group:{_id:"$name", ratings_avg:{$max:"$ratings_avg"}}},`
`{$project:{_id:0, "name":"$_id", ratings_avg:1}},`
`{$sort:{ratings_avg:-1}},`
`{$limit: 3}`
`])`

* How to find a sub document called 'reviews' ==> db.cafescollection.find({} , {'reviews.details' : 1})

* Find top three rated Cafes - whole object<br/>
`db.cafes.aggregate([`
`{$sort:{ratings_avg:-1}},`
`{$limit: 3}`
`])`



## Deleting
* How to drop a collection db.cafescollection.drop()


## Updating
* How to update the users password
`db.users.updateOne({ "name" : "Jade" }, {"$set": {'password': "JDJiJDEyJFRlWnRMSGZHUlU4TlFXMlVBaEhuck85QWxDWngwR1lKbmtUWE9xWXBHMzl2TzVocDFJRlFT", }}, upsert=true)`<br/>

* Remove the old review for a given use <br/>
`db.getCollection('cafes').updateOne(`
    `{"_id" : ObjectId("5f50e51c444eb08c9055403a"),"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09")`        
    `},`
    `{`
        `$unset: `
        `{`
            `"reviews.$.details" : 1`
        `}`
    `}`
`)`

* Add the new review <br/>
`db.getCollection('cafes').updateOne(`
    `{"_id" : ObjectId("5f50e51c444eb08c9055403a"),"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09")`
        
    `},`
    `{`
        `$set: `
        `{`
            `"reviews.$.details" : "Really Really Really nice"`
        `}`
    `}`
`)`

* Update a review for a given user <br/>
`db.getCollection('cafes').updateOne(`
    `{"_id" : ObjectId("5f50e51c444eb08c9055403a"),"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09")`
        
    `},`
    `{`
        `$set: `
        `{`
            `"reviews.$.details" : "Really Really Really Really nice"`
        `}`
    `}`
`)`


* Using addToSet <br/>
`db.getCollection('cafes').update(`
    `{"_id" : ObjectId("5f50e51c444eb08c9055403a"),"reviews.user_id" : ObjectId("5f4d3e76b185468fc2e9be09")`     
    `},`
    `{`
        `$addToSet: `
        `{`
            `"reviews" :`
            `{ $each: `
                `[ `
                    `{`
                        `"user_name" : "Jade",`
                        `"user_id" : ObjectId("5f4d3e76b185468fc2e9be09"),`
                        `"details" : "Really Really Really Really nice"`
                    `}`
                `]`
           `}`
        `}`
    `}`
`)`

### Adding
* How to add a favourite to users
db.users.update({"name" : "JadeO"}, { $addToSet: { favourites: ObjectId("5f4bca9026e1755ced5287ba") }} )<br/>
## how to add a new review to the reviews array<br/>
`var moher = db.cafes.findOne({name: "Moher Cottage"})`<br/>
`moher.reviews[moher.reviews.length] = {  "user_name" : "Precious", "details" : "Really nice staff and food" }` <br/>
or use this method <br/>
`db.cafes.findOne({name: "Moher Cottage"}).reviews[moher.reviews.length] = {  "user_name" : "John", "details" : "Really nice staff , atmosphere and food" }`<br/>

* Add a new review to the cafes collectioin ==> db.cafes.updateOne( { "_id" : ObjectId("5f4e37634a8b7ac6b9c47f5b")} , {  $push : { "reviews" : { "user_id" : ObjectId("5f4e37634a8b7ac6b9c47f5b") , "details" : "These are the details"} } })<br/>

* How to add a new review to a particular Cafe<br/>
This will remove the other details<br/>
`db.cafes.update({ "name" : "Bean in Dingle" } , {"reviews" : [ { "user_name" : "Jade", "details" : "Ah Lads fabulous  location and very helpful staff!" } ] })` <br/>

### Removing
* Remove a favourite for a particular cafe and user ==> db.cafes.update( { "_id" : ObjectId("5f4e37634a8b7ac6b9c47f62") } , { $pull: { "favourites" : { "user_id" : ObjectId("5f4d3e76b185468fc2e9be09")}  } } )

* Remove a review for a particular collection == > db.cafes.update( { "_id" : ObjectId("5f4e37634a8b7ac6b9c47f62") } , { $pull: { "reviews" : { "user_id" : ObjectId("5f4d3e76b185468fc2e9be09")}  } } )<br/>

### Inserting
* How to insert a document with a nested array or sub document
`db.cafescollection.insertMany( [`
`{ "name" : "Moher Cottage", "location" : "Clare", "address" : "Cliffs of Moher, St Brigid's Well, Co. Clare, Ireland", "imagepath" : "images/1.jpg", "reviews" : [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee and very handsome staff!" },] },`<br/>
`{ "name" : "Dodi", "location" : "Clare", "address" : "Main St, Dough, Lahinch, Co. Clare, Ireland", "imagepath" : "images/2.jpg","reviews" : [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee and  helpful staff!" },] },`<br/>
`{ "name" : "Ground & Co", "location" : "Galway", "address" : "Aquarium Building, Salthill, Co. Galway, Ireland", "imagepath" : "images/3.jpg","reviews" :  [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee and very helpful staff!" },] },`<br/>
`{ "name" : "This Must Be The Place", "location" : "Mayo", "address" : "High St, Cahernamart, Westport, Co. Mayo, F28 Y440, Ireland" , "imagepath" : "images/4.jpg", "reviews" :  [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee and very efficient staff!" },] },`<br/>
`{ "name" : "My Boy Blue", "location" : "Kerry", "address" : "Holyground, Dingle, Co. Kerry, Ireland", "imagepath" : "images/5.jpg", "reviews" : [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee" },] },`<br/>
`{ "name" : "Bean in Dingle", "location" : "Kerry", "address" : "Green St, Dingle, Co. Kerry, Ireland", "imagepath" : "images/6.jpg", "reviews" :  [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee, great service and very helpful staff!" },] },`<br/>
`{ "name" : "Foam", "location" : "Donegal", "address" : "Main St, Drumacrin, Bundoran, Co. Donegal, F94 N281, Ireland" ,"imagepath" : "images/7.jpg", "reviews" :  [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee and food!" },] },`
`{ "name" : "The Old Barracks Roastery", "location" : "Tipperary", "address" : "Birdhill, Co. Tipperary ", "imagepath" : "images/8.jpg", "reviews" :  [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely location and very helpful staff!" },] },`
`])`<br/>

* How to Insert one new entry
`db.cafescollection.insertOne(  { "name" : "The Coffee Pot", "location" : "Clare", "address" : "The Coffee Pot, St Mary's Well, Co. Clare, Ireland", "imagepath" : "images/10.jpg", "reviews" : [ { "user_id": new ObjectId("5f37de16eff979e210406d81"),"details": "Lovely coffee and very handsome staff!" }]} )`


# Joins
* how to join two collections, combining review and user details
 db.cafes.aggregate([{ $lookup: { from: "users" , localField: "user_id", foreignField: "user_id", as: "userdetails" }  }]).pretty()






# MongoDB
## Useful Links
* [Youtube Tutorial on adding data to arrays in MongoDB](https://www.youtube.com/watch?v=dASbEwp79pg)
* [Nested Arrays in MongoDB](https://stackoverflow.com/questions/17303833/mongodb-nested-array-query)
* [Tutorial showing MQL for nested documents](https://docs.mongodb.com/manual/tutorial/query-embedded-documents/)
* [How to insert data into an existing sub document](https://stackoverflow.com/questions/40758606/how-to-insert-document-or-fields-in-nested-documents-in-mongo)
