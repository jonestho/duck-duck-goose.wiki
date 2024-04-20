# Duck, Duck, Goose - Android Studio Tutorial
Thomas Jones, Jenna Lee, Jeffrey Sheets

## Overview
The platform area which this tutorial is focused on is Android Game Development. The game which this tutorial will be teaching you to implement is called Duck, Duck, Goose.

Duck, Duck, Goose is an incremental game based off of games akin to the classic indie game, Cookie Clicker. As the name suggests, the game’s general idea plays off the classic children’s game “Duck, Duck, Goose”, and will start with a single bird for the player to interact with. Like other incremental games, the goal of the game is to accumulate honks through tapping a button which triggers the bird to honk.

Over time, as the player gains more honks, they are able to use these as a currency to buy upgrades that evolve the duck both in looks (duckling → duck → goose) and in gradually increasing honks per tap. The player is also able to buy things idle helpers - idle helpers permanently accumulate honks in the background without you manually needing to tap. Your idle helpers’ ability to accumulate honks is also affected by your current upgrades. This game does not have a set end, meaning the only real goal is to just keep trying to make your honk production more and more efficient.

## Getting Started
The IDE used to implement this game is Android Studio - the version used is Iguana 2023.2.1, which can only be used with an AGP of version 3.2-8.3.

Android Studio Download Link: https://developer.android.com/studio

We also created various digital art assets to be displayed throughout the game (i.e. the title screen art, the duck art, etc.), which can also be found within the drawable folder in our GitHub repository code (duck-duck-goose/app/src/main/res/drawable). However, you do not need to use these specific assets if you don’t want to, and can instead replace the in-game images with anything you would like.

The link to our Duck, Duck, Goose GitHub repository can be found in the Conclusions section of this tutorial near the end.

## Step-by-Step Coding Instructions
To begin, you open Android Studio and select the “New Project” option. This will take you to a screen with a number of different screen layout options. Select the “Empty Views Activity” option before hitting the “Next” button. Then, name your project whatever you’d like - we chose to name ours “Duck Duck Goose”. Pick a location for your new project to be saved, and then make sure your language chosen is Kotlin. The minimum SDK we used is API 25 (“Nougat”; Android 7.1.1) and the build configuration language we used is Kotlin DSL (build.gradle.kts), which is the recommended option.

In order to test your app, you can either use a physical Android device or a virtual device on your computer. You are able to download a virtual device simulator within Android Studio by selecting the “Device Manager” option on the right side of the main Android Studio project screen, and then selecting the “+” button that appears. From there, you can select a virtual device to download - we chose to use “Medium Phone API 33 Tiramisu - Android 13.0”.

### Log-in Screen
To implement the log-in screen, you first want to go to your package directory and create an activity, LoginActivity, and a Kotlin Class file, LoginViewModel. Before writing the code, you will need to go to the AndroidManifest.xml file and look for the <activity/> tag with the following attribute: android:name=”.LoginActivity.” Once this is found, you need to insert the following code as the last attribute:

```kotlin
<intent-filter>
   <action android:name="android.intent.action.MAIN" />

   <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

This is done so that when the app launches, the user will be presented with the login screen. To design the front-end of the activity, we are going to be using the Layout Editor. You are welcome to design it however you like. In the following figure, the widgets we used are an ImageView, two EditTexts, and two AppCompatButtons.

First, we will need to code the AppCompatButtons in our activity_login.xml file. This is done so we can customize the buttons. We want to make a button for logging the user in and one for creating a new account. In order to do this, use the code sample below as a template and add it to the bottom of the <androidx.constraintlayout.widget.ConstraintLayout/> tag.

```kotlin
<androidx.appcompat.widget.AppCompatButton
   android:id="@+id/button_id_here"
   android:layout_width="wrap_content"
   android:layout_height="wrap_content"
   android:layout_marginTop="64dp"
   android:background="#3F51B5"
   android:enabled="false"
   android:text="Text Goes Here"
   android:textAllCaps="false"
   android:textColor="#FFFFFF" />
```

You are welcome to customize the size, colors, and any other options that are deemed necessary. At this point, the widgets should be visible in the LayoutEditor and you may edit them from there.

![unnamed](https://github.com/jonestho/duck-duck-goose/assets/113050254/d96fdaf6-10f0-41ca-b7af-cef89b8edb82)

For the EditText widgets, you can name the ids however you want, e.g., “user_email,” “user_password, ” and “login/register_button.” The same applies to the text inside the buttons and the EditText hints.

The next and last steps for the login screen are to implement the logic inside the LoginActivity and LoginViewModel files. This will require using observers, coroutines, Firebase interactions, onClickListeners, and addTextChangedListeners.

Inside the LoginViewModel file, initialize the authentication token and userID like so:

```kotlin
private val auth = Firebase.auth
private val _userID: MutableLiveData<String?> = MutableLiveData("")

var isInitialized: Boolean = false

val userID: LiveData<String?> get() = _userID

init{
   _userID.postValue(auth.uid)
}
```

We are using LiveData for our userID because a coroutine is required for us to interact with the Firebase authentication system. Additionally, since we are using an observer, we are using isInitialized as a safety net for when the app launches, i.e., no code inside the observer will run on the initial run of LoginActivity.

To log the user in, we must define a function that takes in two strings: the email address and password. Then, we will need to launch a coroutine on the IO dispatcher using the viewModelScope. Inside, we will need to call the signInWithEmailAndPassword() that is included in the auth property. We will also want to use the .addOnSuccessListener and .addOnFailureListener trailing lambdas to handle each case. If the method succeeds, then the observer is notified with a valid user ID; otherwise, the value of the userID LiveData is set to null. This is what the function should look like:

```kotlin
fun doLogin(email: String, password: String){
   viewModelScope.launch(Dispatchers.IO) {
       auth.signInWithEmailAndPassword(email, password)
           .addOnSuccessListener {
               isInitialized = true
               _userID.postValue(it.user?.uid)
           }.addOnFailureListener {
               isInitialized = true
               _userID.value = null
           }
   }
}
```

The final step is to set up the LoginActivity. Inside the onCreate() method, following the code generated by Android Studio, you will need to initialize the ViewModel and add the Button and EditText views. This can be done by doing the following:

```kotlin
myViewModel = ViewModelProvider(this)[LoginViewModel::class.java]

val loginBtn = findViewById<Button>(R.id.login_button)
val registerBtn = findViewById<Button>(R.id.register_button)

val email = findViewById<EditText>(R.id.user_email)
val password = findViewById<EditText>(R.id.user_password)
```

To avoid errors when logging in with empty fields, we will want to have the Login button enabled only when both email and password boxes have text inside. We can do this by adding an .addTextChangedListener() to both views. Both methods will take the argument “object: TextWatcher,” followed by a trailing lambda. The only method inside that will be used is onTextChanged(). Although the other two, beforeTextChanged() and afterTextChanged(), need to be defined, they can be left empty. Here is a code sample including the logic for allowing the user to log in: (Please note that the unused methods are cut out and take the same parameters).

```kotlin
email.addTextChangedListener(object: TextWatcher {
   override fun onTextChanged(s: CharSequence?, start: Int, before: Int, count: Int) {
       if(email.text.isNotEmpty() && password.text.isNotEmpty()){
           loginBtn.isEnabled = true
       }else{
           loginBtn.isEnabled = false
       }
   }
})

password.addTextChangedListener(object: TextWatcher {
   override fun onTextChanged(s: CharSequence?, start: Int, before: Int, count: Int) {
       loginBtn.isEnabled = email.text.isNotEmpty() && password.text.isNotEmpty()
   }
})
```

Next is to implement the userID observer, as mentioned above. This is where we will use the isInitialized property so the following Snackbar messages do not appear when the app launches. Inside the non-null ID case, we need to create an Intent in order to pass the user information to MainActivity. From that point, the user will transition from the login screen to the main screen by calling startActivity() with the parameter being the Intent created. Below is the observer defined in order to make the activity change:

```kotlin
myViewModel.userID.observe(this){
   if (it != null && myViewModel.isInitialized) {
       val toMain = Intent(this, MainActivity::class.java)
       toMain.putExtra("uid", myViewModel.userID.value)

       startActivity(toMain)
   }
   else{
       if(myViewModel.isInitialized)
           Snackbar.make(loginBtn, "Error: Could not log in", Snackbar.LENGTH_LONG)
               .show()
   }
}
```

The last thing to do in the LoginActivity is to define the onClickListeners for the Login and Register button. The login button will call the doLogin function inside the ViewModel and change the current activity. Similarly, the register button will create a non-data intent and switch to the screen that will allow the user to create an account. This is what will be discussed next.

### Account Creation Screen
To implement the account creation screen, we will need to follow a similar process for creating the Login screen. In this case, we will follow the same process, i.e., creating EditTexts, AppCompatButtons, and any components for decoration. Following the same process for creating the login screen, we will create the following interface:

![unnamed (1)](https://github.com/jonestho/duck-duck-goose/assets/113050254/4d4ff49e-1c45-4fbe-ac93-e1097179911f)

We will then want to create two files–NewAccountActivity and NewAccountViewModel. This game utilizes Firestore, which is included in the Firebase system. We are doing this so the user can save their progress when they log out. Inside the NewAccountViewModel, we will initialize the “db” property in order to access and make changes to our Firebase. Similar to the login screen, we will also create an “auth” property in order to create a new account. We will be working with coroutines again, so we will need to also define observers. In the following code snippet we will have LiveData properties such as account, which checks to see if the account can be created, and isCreated to create data for the user inside Firebase. Please note that since we are working with observers again, we are using an isInitialized property once more.

```kotlin
private val db = Firebase.firestore
val auth = Firebase.auth

private val _account: MutableLiveData<Boolean> = MutableLiveData(false)
private val _isCreated = MutableLiveData<Boolean>()

val account: LiveData<Boolean> get() = _account
val isCreated: LiveData<Boolean> get() = _isCreated
var isInitialized: Boolean = false
```

The game data that is to be stored will consist of “Farmers,” “Honks,” and “Increment.” Farmers will make progress for the user while the game is closed. Honks are the number of clicks the user has done. Increment is how many points the user will get per click. Each of these will get their own key/value pair. This will require three immutable variables that will use the following template: val tempData = hashMapOf(“name” to 0). Please note that the increment will be initialized to 1 instead of 0. These hashmaps are what will be used in the createNewUser defined later in this section.

To create a new account, we will create a function where it launches a Dispatcher.IO coroutine using viewModelScope. This will follow the same pattern and using the same parameters as the login method, only with the createUserWithEmailAndPassword() method instead. In either case, isInitialized will be true but the value of _account may or may not be set to false. 

Creating the data for the user will be done in two functions. First, we will define a function called createNewUserDoc that takes in a username as a String. Inside of a try-catch block, a key/value pair that maps “name” to the username will be defined. Then, createNewUser(username) will be called and will notify the observer if the account was created successfully or not. Here is an example of how this code can be written:

```kotlin
fun createNewUserDoc(username: String) {
   viewModelScope.launch(Dispatchers.IO) {
       try {
           val tempName = hashMapOf("name" to username)
           createNewUser(tempName)

           isInitialized = true
           _isCreated.postValue(true)

       } catch (e: Exception) {
           println("Error: ${e.message}")
           _isCreated.postValue(false)
       }
   }

   isInitialized = true
}
```

For createNewUser(), this is where we will create the appropriate documents for the user data. Inside the accounts collection, we will create a document with the generated user ID followed by a collection called stats. Inside stats, we will create documents to store farmers, honks, and the increment amount. This function will not be launching another coroutine since it is called inside of one. This is how the code should look:

```kotlin
private fun createNewUser(tempName: HashMap<String, String>){
   db.collection("accounts").document(auth.uid!!).set({val test = "test"})
   db.collection("accounts/${auth.uid!!}/stats")
       .document("farmers").set(tempFarmers)
   db.collection("accounts/${auth.uid!!}/stats")
       .document("totalHonks").set(tempHonks)
   db.collection("accounts/${auth.uid!!}/stats")
       .document("honkIncrement").set(tempIncrement)
   db.collection("accounts/${auth.uid!!}/username")
       .document("name").set(tempName)
}
```

Inside NewAccountActivity, we will similarly want to create a ViewModel and create views for all the buttons and EditText components in our interface. This will be followed by two observers that will work hand-in-hand. When someone creates an account, the account observer will be notified and then try to create data for the new user by using the createNewUserDoc function. This is done in the following code sample:

```kotlin
myViewModel.isCreated.observe(this){
   if (myViewModel.isCreated.value!!) {
       val toMain = Intent(this, MainActivity::class.java)
       toMain.putExtra("uid", myViewModel.auth.uid.toString())

       finish()
       startActivity(toMain)
   } else
       if(!myViewModel.isCreated.value!!)
           Snackbar.make(
               username, "Error: A server error has occurred.",
               Snackbar.LENGTH_LONG
           ).show()
}

myViewModel.account.observe(this){
   if (it && myViewModel.isInitialized) {
       myViewModel.createNewUserDoc(username.text.toString())
   } else {
       if(myViewModel.isInitialized)
           Snackbar.make(
               username, "Error: Account could not be created.",
               Snackbar.LENGTH_LONG
           ).show()
   }
}
```

The last two implementations are the setOnClickListeners. Upon clicking the cancel button, finish() will be called. When clicking on the button to create a new account, it will test each case for invalid/empty fields, e.g., the password is invalid since the verification field does not match the one given. If no problems occur, then the doSignUp function will be called with the email address and password provided by the user. Here is one way to implement the logic for the click handler:

```kotlin
createBtn.setOnClickListener{
   if(actualPassword.text.toString() != password.text.toString())
       Snackbar.make(
           password, "Error: Passwords do not match.",
           Snackbar.LENGTH_LONG
       ).show()
   else if(actualPassword.text.toString().isEmpty() &&
       password.text.toString().isEmpty())
       Snackbar.make(
           password, "Error: Please enter a password.",
           Snackbar.LENGTH_LONG
       ).show()
   else if(email.text.toString().isEmpty())
       Snackbar.make(
           password, "Error: Please enter an email address.",
           Snackbar.LENGTH_LONG
       ).show()
   else if(username.text.toString().isEmpty())
       Snackbar.make(username, "Error: Please enter a nickname.",
           Snackbar.LENGTH_LONG).show()
   else
       myViewModel.doSignUp(email.text.toString(), password.text.toString())
}
```

Upon following all these steps, the application will be ready to accept new users and allow them to play the game.

### Main Game Activity Screen
To implement the main game activity screen in your activity_main.xml file, we will once again follow a similar process to how we created the previous screen - however, the specific components we will use this time consist of 6 TextViews, 1 ImageView, 3 Buttons, and 2 Toolbars (the toolbars are used solely for decoration at the top and bottom of the screen). Following the same general process for creating the previous screens, we will create the following interface:

![Capture](https://github.com/jonestho/duck-duck-goose/assets/113050254/083d83aa-de87-4553-8e2e-7ee2fc80206b)

Shown above on the left is how the main game activity interface will look while in the Android Studio xml editor, while on the right is how the interface actually looks while being used.

The top left TextView within the top toolbar will display “[the player’s username]’s Total Honks”, while the TextView immediately to the right of it will display the player’s total honks - this can be seen in effect on the right-side interface. The TextViews below the top toolbar display the total number of idle helpers/farmers and the current number of honks that will be gained per click. 

Next, we will want to work on two files for the main activity – MainActivity.kt, which should have initially been made when you first created your Android Studio Project, and MainViewModel.kt, which you will need to create. 

We will start work inside the MainViewModel, where we will once again need to initialize the db variable in order to access and make changes to our Firebase data. In the code snippet shown below, we will again have LiveData properties - for example, totalClicks increments per user click in the game activity and updates on screen through use of an observer in MainActivity. We also will need to create a function, which is named setUID below, that will store the current user’s ID in Firebase - this will let us access and update the player’s stored data.

```kotlin
// mutable data
private val _gooseName = MutableLiveData<String>("")
private val _totalClicks = MutableLiveData<Int>(0)
private val _clickIncrement = MutableLiveData<Int>(1)
private val _idleClickers = MutableLiveData<Int>(0)

// accessible mutable data
val gooseName: LiveData<String> get() = _gooseName
val totalClicks: LiveData<Int> get() = _totalClicks
val clickIncrement: LiveData<Int> get() = _clickIncrement
val idleClickers: LiveData<Int> get() = _idleClickers

// firebase vars
private val db = Firebase.firestore
private var uid: String = ""

// firebase logic
fun setUID(uid: String){
   this.uid = uid
}
```

In order to pull the player’s data from Firebase, we will use the uid variable in our next two functions: loadUsername() and loadStats(). As shown below, we will want to set up a coroutine in each function in order to complete actions that may take some time to complete. We will want to access the specific documents shown below in the user’s Firebase data in order to set our private variables shown above to the user’s saved data.

```kotlin
fun loadUsername(){
   viewModelScope.launch(Dispatchers.IO) {
       db.collection("accounts/${uid}/username")
           .document("name")
           .get()
           .addOnSuccessListener { document ->
               _gooseName.value = document.data!!["name"].toString()
           }
   }
}

fun loadStats(){
   viewModelScope.launch(Dispatchers.IO) {
       db.collection("accounts/${uid}/stats")
           .document("farmers")
           .get()
           .addOnSuccessListener { document ->
               _idleClickers.value = document.data!!["farmers"].toString().toInt()
           }

       db.collection("accounts/${uid}/stats")
           .document("totalHonks")
           .get()
           .addOnSuccessListener { document ->
               _totalClicks.value = document.data!!["honks"].toString().toInt()
           }

       db.collection("accounts/${uid}/stats")
           .document("honkIncrement")
           .get()
           .addOnSuccessListener { document ->
               _clickIncrement.value = document.data!!["inc"].toString().toInt()
           }
   }
}
```

Below is the implementation of the saveStats() function. This saves the number of farmers, honks, and how many honks are incremented per click to Firestore. This can be loaded back in when the user logs back in so they don’t lose the progress they’ve made.

```kotlin
fun saveStats(){
   viewModelScope.launch(Dispatchers.IO) {
       db.collection("accounts/${uid}/stats").document("farmers")
           .update("farmers", _idleClickers.value)
       db.collection("accounts/${uid}/stats").document("totalHonks")
           .update("honks", _totalClicks.value)
       db.collection("accounts/${uid}/stats").document("honkIncrement")
           .update("inc", _clickIncrement.value)
   }
}
```

The next function we will be implementing is the addClicks() function, which contains the logic for increasing the player’s totalClicks value. It simply increases the player’s total honks depending on the current amount of honks gained per click as per the player’s upgrades.

```kotlin
fun addClicks() {
   _totalClicks.value = _clickIncrement.value?.let { _totalClicks.value?.plus(it) }
}
```

We will also need to create a function that takes in incoming information from the shop screen, which will be implemented in the next section. It may be beneficial to come back to this portion after you have followed the shop activity tutorial section to gain a better understanding of this function, though you do not need to in order to generally understand its functionality. We will take in honks, inc, and idle as arguments, which will then be used to update the player’s totalClicks, clickIncrement, and idleClickers values.

```kotlin
fun updateFromShop(honks: Int, inc: Int, idle: Int) {
   _totalClicks.value = honks
   _clickIncrement.value = _clickIncrement.value?.plus(inc)
   _idleClickers.value = _idleClickers.value?.plus(idle)
}
```

This next code snippet is the implementation of the idle clicker. You start by creating an object timer. Then you can use the schedule() function to override how the TimerTask() is run. In this case you want it to add whatever your current click increment is to the totalClicks for every farmer you have. The delay parameter dictates how long the timer waits after it is called to start. You’ll want to set this to 0 so there is no delay after it is called. The other parameter called period is how long the timer waits before incrementing the total clicks by one. The period is measured in milliseconds. So in this case the timer is waiting 1000 milliseconds (or one second) between increments. This is called in the MainActivity with the other functions like loadUsername() and loadStats().

```kotlin
fun idleClicks(){
   val timer = Timer()
   viewModelScope.launch(Dispatchers.IO) {
       timer.schedule(object : TimerTask() {
           override fun run() {
               _totalClicks.postValue(_idleClickers.value?.let { _totalClicks.value?.plus(it * _clickIncrement.value!!) })
           }
       }, 0, 1000)
   }
}
```

This completes our work on the MainViewModel.

Next, we will begin work on the MainActivity file, where you will want to start with the following line of code, which will allow for later initialization of myViewModel within the onCreate function:

```kotlin
lateinit var myViewModel: MainViewModel
```

Beneath this line, you will also want to create a private variable named prefLauncher, which will be used later in the code to receive incoming shop data about any items that may have been purchased. It does this by calling the updateFromShop() function within myViewModel.

```kotlin
// two-way navigation with shop activity
private val prefLauncher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()){
   if(it.resultCode == Activity.RESULT_OK){
       val updatedHonks = it.data!!.getIntExtra("honks", 0)
       val updatedInc = it.data!!.getIntExtra("inc", 0)
       val updatedIdle = it.data!!.getIntExtra("idle", 0)

       myViewModel.updateFromShop(updatedHonks, updatedInc, updatedIdle)
   }
}
```

Next, within your onCreate function, you will want to initialize your myViewModel variable as your MainViewModel. You will also want to create variables for each of your activity_main.xml interface components, which can be named as whatever you choose.

```kotlin
// bird image
val birdImage = findViewById<ImageView>(R.id.birdImage)

// honk sound
val honk = MediaPlayer.create(this, R.raw.honk_sound)

// buttons
val quitBtn = findViewById<Button>(R.id.quitBtn)
val shopBtn = findViewById<Button>(R.id.shopBtn)
val honkBtn = findViewById<Button>(R.id.honkBtn)

// textviews
val gooseName = findViewById<TextView>(R.id.gooseName)
val totalHonks = findViewById<TextView>(R.id.totalHonks)
val totalFarmers = findViewById<TextView>(R.id.totalFarmersNum)
val honkInc = findViewById<TextView>(R.id.honksPerClickNum)
```

We will also need to call some myViewModel functions in order to initially set values according to the player’s stored data from Firebase. This is done by first getting the player’s user ID from the intent sent by the LoginActivity or NewAccountActivity, and then using that uid within the loadUsername() and loadStats() functions. We also need to call the idleClicks() function to begin the farmers’ honk accumulation in the background.

```kotlin
myViewModel.setUID(intent.getStringExtra("uid")!!)
myViewModel.loadUsername()
myViewModel.loadStats()
myViewModel.idleClicks()
```

Shown below are all the observers that will be needed for this activity - there is one for the player’s gooseName (username), totalClicks, idleClickers, and clickIncrement values. This will allow each value to be updated when they are pulled from Firebase and when they are updated due to an upgrade or farmer. Within the clickIncrement observer, we also need to set up some logic to change the appearance of our bird depending on the current clickIncrement value - we chose to have the duckling shown for values at/below 3, the duck for values at/below 7, and various geese to be shown for values at/below 14, 22, and above. However, you can feel free to set these values to any levels that you would like.

```kotlin
// observers
myViewModel.gooseName.observe(this) {
   val name = it.toString()
   gooseName.text = "${name}'s Total Honks: "
}

myViewModel.totalClicks.observe(this){
   val hCount = it.toString()
   totalHonks.text = "$hCount"
}

myViewModel.idleClickers.observe(this){
   val fCount = it.toString()
   totalFarmers.text = "$fCount"
}

myViewModel.clickIncrement.observe(this){
   val iCount = it.toString()
   honkInc.text = "$iCount"

   // update bird type depending on honk increment
   if (myViewModel.clickIncrement.value!! <= 3) {
       birdImage.setImageResource(R.drawable.duckling)
   } else if (myViewModel.clickIncrement.value!! <= 7) {
       birdImage.setImageResource(R.drawable.duck)
   } else if (myViewModel.clickIncrement.value!! <= 14) {
       birdImage.setImageResource(R.drawable.goose1)
   } else if (myViewModel.clickIncrement.value!! <= 22) {
       birdImage.setImageResource(R.drawable.goose2)
   } else {
       birdImage.setImageResource(R.drawable.goose3)
   }
}
```

Next, we will implement functionality for our buttons through setOnClickListener. First is the honkBtn, which will trigger the honk sound effect (covered in our Further Discussion section) and call the addClicks() function from myViewModel. Next is the shopBtn, which will create the Intent toShop. This will be used to carry the totalClicks value (via toShop.putExtra()) to the ShopActivity. Lastly is the quitBtn, which just exits the current game activity and sends the player back to the LoginActivity.

```kotlin
// buttons
honkBtn.setOnClickListener {
   honk.start()
   myViewModel.addClicks()
}

shopBtn.setOnClickListener {
   val toShop = Intent(this, ShopActivity::class.java)
   toShop.putExtra("honks", myViewModel.totalClicks.value)

   shopLauncher.launch(toShop)
}

quitBtn.setOnClickListener {
   finish()
}
```

Finally, this code snippet below shows that you have to override the onStop() function (outside of your onCreate function) and call saveStats() from the MainViewModel. This will make the Firestore stats update every time the main screen is stopped, whether that be from being pushed to the background of the app or the app being closed.

```kotlin
override fun onStop() {
   super.onStop()
   myViewModel.saveStats()
}
```

Completing all of these steps will allow you to begin playing the main gameplay loop without shop and item functionality.

### Shop Screen
To implement the shop screen, you will need to create three files: ShopActivity, ShopAdapter, and ShopViewModel. Similar to the previous steps, we will start by building the front-end of the activity first. In our Layout Editor, we will follow the same process we have been for creating AppCompatButtons. One is going to be a return button and the other will be to buy an item. This time we are going to use a new widget called a RecyclerView. This will provide a comprehensive list of what items we want to buy.

To create items for the RecyclerView, you will need to first create a new .xml file inside the res/layout directory. In our example, it is called shop_item.xml. Then, you will need to view the code inside the Layout (.xml) file for the ShopActivity and find the RecyclerView tag, e.g., <androidx.recyclerview.widget.RecyclerView/>. At the bottom, add the following attribute: tools:listitem=”@layout/shop_item”/>. 

Now, you can go into the Layout Editor and start making the design for the item(s). In our example we used a ConstraintLayout, three TextViews, and an ImageView. The following images show the individual item by itself and inside the RecyclerView:

![unnamed (2)](https://github.com/jonestho/duck-duck-goose/assets/113050254/8b4135a7-23c3-46d3-a023-68c90638ee97)
![unnamed (3)](https://github.com/jonestho/duck-duck-goose/assets/113050254/804aafed-90d4-4475-9f64-f7562c897da1)

Now, we will need to set up our ShopAdapter file. This is done so each item in our RecyclerView is represented correctly, e.g., an item might not be available due to the lack of points the user has. This can be set up in several different ways; however, the following pattern is effective in setting up an adapter file: define the appropriate parameters that will provide data and adjust the appearance of the item(s) accordingly and declare variables that will hold the views of the widgets. The following figure demonstrates one possible way to do this:

```kotlin
class ShopAdapter(val shopItems: ArrayList<Item>, val userCurrency: Int,
                 val selectListener: (Item, Boolean)-> Unit):
   RecyclerView.Adapter<ShopAdapter.ViewHolder>() {
   var selectedPos = RecyclerView.NO_POSITION

   class ViewHolder(view: View): RecyclerView.ViewHolder(view) {
       val itemName: TextView
       val description: TextView
       val cost: TextView
       val itemPic: ImageView

       init {
           itemName = view.findViewById(R.id.item_name)
           description = view.findViewById(R.id.item_desc)
           cost = view.findViewById(R.id.item_cost)
           itemPic = view.findViewById(R.id.shop_item_image)
       }
   }
```

The only two methods that need to be overriden, although you can use more, are onCreateViewHolder(), onBindViewHolder(), and getItemCount(), which is self-explanatory. Overriding onCreateViewHolder() allows for a list item to be appended to the RecyclerView. When utilizing the onBindViewHolder() method, this will fill each item with the appropriate data in each view. The following code snippet is one way you can write the logic for these functions:

```kotlin
   override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
       val v = LayoutInflater.from(parent.context)
           .inflate(R.layout.shop_item, parent, false)
       return ViewHolder(v)
   }

   override fun onBindViewHolder(holder: ViewHolder, @SuppressLint("RecyclerView") position: Int) {
       holder.itemView.isSelected = selectedPos == position
       val item = shopItems.get(position)

       holder.itemName.text = "${item.name}"
       holder.description.text = "${item.description}"
       holder.cost.text = "Cost: ${item.cost}"

       holder.itemView.setBackgroundResource(if(position == selectedPos)
           R.color.colorEnabledBackground  else androidx.browser.R.color.browser_actions_bg_grey)

       // set shop item images
       when(item.name){
           "Coffee" -> holder.itemPic.setImageResource(R.drawable.coffee)
           "Fun Dip" -> holder.itemPic.setImageResource(R.drawable.fundip)
           "Farmer" -> holder.itemPic.setImageResource(R.drawable.farmers)
       }

       if(!item.bought || item.cost > userCurrency)
           holder.itemView.isClickable = false

       holder.itemView.setOnClickListener {
           selectedPos = position
           notifyDataSetChanged()
           selectListener(item, true)
       }
   }

   override fun getItemCount(): Int = shopItems.size
}
```

Now that the ShopAdapter is set, we can set up our ShopViewModel. Since our activity displays the current points, we will need to once again use LiveData to update our interface. In our case, we will name it updateShop and use a boolean–it does not matter if it is true or false, the value just updates every time an item is bought. The items used for the RecyclerView will be stored in this file along with the number of honks (points) the user has. To set these two properties, we can create a loadData() function that takes in your choice of parameters–in our case we used an ArrayList<Item> called “items” and an Int value called “currency.” Inside this function we simply just set our properties to the values passed in.

For buying an item, three cases must be considered: the user can buy the item, the item is too expensive, or an item was not selected. The following figure shows one of the several ways this can be done: (Note that the reason it returns an integer will be explained later when building the Shop Activity–the ViewModel work can be done before or after setting up the ShopActivity file).

```kotlin
fun purchaseHandler(recyclerView: RecyclerView): Int {
   val shopAdapter = recyclerView.adapter as? ShopAdapter

   return if (shopAdapter?.selectedPos != RecyclerView.NO_POSITION) {
       val selectedItem = shopAdapter?.shopItems?.get(shopAdapter.selectedPos)
       if (selectedItem?.cost!! > currencyAmount) 1
       else {
           currencyAmount -= selectedItem.cost
           0
       }
   } else 2
}
```

Our final step is to create our ShopActivity. After initializing the ViewModel, you will need to create an ArrayList<Item> with the Item objects. (The reason we are not defining this in the ViewModel is because the appearance of the RecyclerView will always be the same in our case. We pass it into the ViewModel in case any business logic needs to be done.) After this, we will define the values that will change as items are bought–these will be passed back to the main activity through an intent. Here is what it will look like:

```kotlin
myViewModel.currencyAmount = intent.getIntExtra("honks", 0)
var increments = 0
var idles = 0
```

Next, we will need to do the following: store our RecyclerView, call the loadData() method in our ViewModel, create our ShopAdapter with our data, and set our layoutManager property to be a LinearLayoutManager and use the ShopActivity as its context. The reason we pass our data inside the ShopAdapter is so we can set the status of the ViewHolder(s), e.g., see if it is clickable or not. The following code snippet performs these operations:

```kotlin
recyclerView = findViewById<RecyclerView>(R.id.shop_items)
myViewModel.loadData(data, myViewModel.currencyAmount)

recyclerView.adapter =
   ShopAdapter(myViewModel.shopItems!!, myViewModel.currencyAmount)
       { item: Item, isSelected: Boolean -> }

recyclerView.layoutManager = LinearLayoutManager(this)
```

For our updateShop observer, we will simply take the TextView for the current points and update it. All that is left is storing the views for the buttons and setting the click handlers. For the done button, all that needs to be done is to create an intent and call putExtra and provide the current number of points, number to increment, and amount of farmers bought. Following best practices for intents should also be considered, i.e., calling setResult(RESULT_OK, intentName) and finish(). The button to buy an item will call the purchaseHandler method and use a when statement to evaluate each case. If an item was successfully purchased, it will go through another when statement to determine which item was bought and then notify the observer. This logic is demonstrated in the following code sample:

```kotlin
buyBtn.setOnClickListener{
   val result = myViewModel.purchaseHandler(recyclerView)

   when(result){
       1 -> Snackbar.make(doneBtn,
           "Error: You do not have enough points to buy this.",
           Snackbar.LENGTH_LONG).show()
       2 -> Snackbar.make(doneBtn, "Error: Please select an item to buy."
           , Snackbar.LENGTH_LONG).show()
       else -> {
           Snackbar.make(doneBtn, "Success: Item purchased!"
               , Snackbar.LENGTH_LONG).show()

           val shopAdapter = recyclerView.adapter as? ShopAdapter
           val selectedItem = shopAdapter?.shopItems?.get(shopAdapter.selectedPos)

           when(selectedItem!!.name){
               "Coffee" -> increments += 1
               "Fun Dip" -> increments += 5
               "Farmer" -> idles += 1
           }

           myViewModel._updateShop.value = true
       }
   }
}
```

At this point, the ShopActivity is now fully functional and can provide items that the user wishes to buy. The items come into action when the user switches back to the main screen and/or logs off–depending on if they purchased any farmers.

## Further Discussion
If you wish to add music and other sounds in the game, you can do so using the MediaPlayer class in Kotlin. Adding sounds for specific events is straightforward; however, implementing background music requires a Service to be created. The following instructions will demonstrate how music can be played while the application is open.

First, we want to check to see if the “raw” subdirectory exists in res. If not, create a new directory with that name and add your audio file(s) to it. Keep in mind that it must be lowercase and use underscores. In our example, we will be using .mp3 files–but other audio formats are supported as well.

Inside the package directory, create a new Kotlin class file that you will create your Service in. The methods that need to be overridden depend on the use cases your Service will have. In general, it is good practice to have onCreate, onStartCommand, onDestroy, and onBind defined even if you do not use some of them. 

As a lateinit var, declare your MediaPlayer property. Then, inside onCreate, you will initialize the MediaPlayer using the create method with the class as the context followed by the .mp3’s resource ID. To have it constantly running, set the isLooping property of the MediaPlayer to true. If desired, call the MediaPlayer setVolume method as well. Here is how it should look:

```kotlin
override fun onCreate(){
   super.onCreate()
   musicPlayer = MediaPlayer.create(this, R.raw.game_music)
   musicPlayer.isLooping = true
   musicPlayer.setVolume(100f, 100f)
}
```

We will see shortly that inside our launcher activity, e.g., LoginActivity, we call startService(); this is what onStartCommand is for. All we have to do is call the start() method for the MediaPlayer and return the START_STICKY value. When the app is closed, it will run onDestroy which will require the stop() method to be called, followed by the release() method–this releases the resources that have been used by the service. Lastly, onBind will just return null.

Inside our launcher activity, all that needs to be done is to create an Intent using the service class that was created, followed by the startService call–which takes in the intent as a parameter. It should look like this:

```kotlin
val intent = Intent(this, GameMusicService::class.java)
startService(intent)
```

Upon launching the application, the user should be able to hear the music. Please note that services are not required for sounds to be played for events, e.g., clicking a button. To create the honk sound, you can create a new MediaPlayer object, call create(), and then call start(). This will all be inside an event handler, e.g., a click listener.

## Conclusions
Let’s quickly summarize each main section of the app.

First, we have the Login screen - this screen has the LoginActivity.kt, LoginViewModel.kt, and activity_login.xml files. The LoginActivity.kt and LoginViewModel.kt files handle updating the Login screen’s UI and controlling its logic respectively. The activity_login.xml file contains the Login screen’s interface layout.

Next, we have the New Account screen - this screen has the NewAccountActivity.kt, NewAccountViewModel.kt, and activity_new_account.xml files. The NewAccountActivity.kt and NewAccountViewModel.kt files handle updating the New Account screen’s UI and controlling its logic respectively. The activity_new_account.xml file contains the New Account screen’s interface layout.

Then, we have the Main Gameplay screen - this screen has the MainActivity.kt, MainViewModel.kt, and activity_main.xml files. The MainActivity.kt and MainViewModel.kt files handle updating the Main Gameplay screen’s UI and controlling its logic respectively. The activity_main.xml file contains the Main Gameplay screen’s interface layout.

After that, we have the Shop screen - this screen has the ShopActivity.kt, ShopAdapter.kt, ShopViewModel.kt, activity_shop.xml, and shop_item.xml files. The ShopActivity.kt and ShopActivity.kt, and ShopViewModel.kt files handle updating the Shop screen’s UI, implementing its RecyclerView, and controlling its logic respectively. The activity_shop.xml file contains the Shop screen’s interface layout - including a RecyclerView to display shop items on sale. The shop_item.xml file contains the layout for each of the activity_shop.xml file’s RecyclerView items.

Additionally, we have the drawable folder, which contains all of the game’s digital art assets used throughout the app’s various screens.

Finally, we have the GameMusicService.kt file, which controls the game’s sound effects and background music.

Overall, this app tutorial is intended to instruct the reader how to create a general incremental app - meaning that there is plenty of room to change and add your own ideas to the app as you see fit. For example, we decided to create our own digital art assets to be used within our game because we had the available resources to do so ourselves; however, if you do not wish to use ours or create your own as we did, another available option would be to browse Lottie Animations for some assets to use.

LottieFiles Website Link: https://lottiefiles.com/

You may find some other assets on Lottie that you would like to use instead when creating your own version of our app - they are not in the form of PNGs however, so you may need to take a slightly different approach to implementing them, but the general idea would still be similar.

You could also feel free to switch out the music or sound effects used in-game. For our background music, we used a copyright-free song by Kevin McLeod called “Itty Bitty 8 Bit”: https://www.youtube.com/watch?v=k8p6hGkdmkY 

Please feel free to reference our GitHub code: https://github.com/jonestho/duck-duck-goose

## See Also
If you would like to read more about what an Incremental game may consist of, follow this link to the topic’s Wikipedia page which covers the idea in more detail: https://en.wikipedia.org/wiki/Incremental_game
