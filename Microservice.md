1. ## Microservice Design
We are using a serverless service(FaaS) provided by Google's Firebase. Our App communicates with the Users API and the Audio Track API, which in turn sends commands to the Serverless entity to process using our microservice.
![](https://cdn.discordapp.com/attachments/805947878802587660/839611250077728778/unknown.png)


2. 
Note: All the CRUD that we have in our api is mapped to the function provided by GOOGLE CLOUD FaaS service. At run time audio ids and comment ids are generated but for the purpose of demoing the API you can create an id that is unique to prevent overwriting.


- Audio_track Object: 
`{
  "audio_id1" : {
    "comments" : "whatever comments",
    "file-location" : "url",
	"likes" : "some-number",
	"rating" : "some-number",    	
	"title" : "some title",
    "username" : "some-username" 	
  }
}`
## Audio Track API
  * add_new_audio(json_audio_object) returns bool \
`curl -X PATCH -d'{ "audio_id555" : { "comments" : "whatever comments", "file-location" : "url", "likes" : "some-number", "rating" : "some-number", "title" : "some title", "username" : "some-username" } }' 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files.json'`
  * get_comments(audio_id) returns json \
`curl 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files/abc1/comments.json?print=pretty'` 
  * add_new_comments(audio_id, user_id, comment_id) returns json \
`curl -X PATCH -d'{"user50": "I love this track, Good job"}' 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files/abc2/comments_id1.json'` 
  
 
  * get_rating(audio_id)returns json
  `curl 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files/abc1/rating.json?print=pretty'` 
 
  * get_likes(audio_id)returns json \
  `curl 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files/abc1/likes.json?print=pretty'` 
 
  * get_username(audio_id)returns json \
  `curl 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files/abc1/username.json?print=pretty'` 
 
  * get_file_location(audio_id)returns json \
`curl 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files/abc1/file-location.json?print=pretty'`
 
  * remove_audio(audio_id) return null \
`curl -X PUT -d'{}' 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files/abc1.json'`
 
  * get_all_audio(void) returns a json object \
  `curl 'https://jamsession-2fc87-default-rtdb.firebaseio.com/all-audio-files.json?print=pretty'`

3. We are using a very light weight microservice (FaaS) provided by Google Could services namely, real-time database, Firestore storage, and Authentication. This is independent from our app. All we do is write code using the functions provided by Google that will connect to these services.  This is very cost effective as it does not require big cost to put up infrastructure such as a SERVER. As a start-up we don't have to pay upfront to start using their functions to connect to their cloud services.

4. To maintain and ensure data consistency, we use a unique id that is generated at run of the creation of a new audio track. The same procedure is done for the comments objects so that new audio track objects won't overwrite any existing audio that may have the same name.

5. Our service is called asynchronously via HTTP requests GET and PUT.