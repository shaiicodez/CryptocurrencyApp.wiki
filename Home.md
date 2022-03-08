**Welcome to the CryptocurrencyApp wiki!**

**<ZERO DRAFT - NOTES >**
# Project Overview 
A Clean Architecture Cryptocurrency App. That uses:
- MVVM Architecture
- Retrofit & API
- Dependency Injection (Dagger & Hilt)
- Use Cases
- Jetpack Compose.


# API used
Coin Paprika API: coinpaprika.com

Get coins route: https://api.coinpaprika.com/v1/coins

Get a coin by ID route: https://api.coinpaprika.com/v1/coins/btc-bitcoin



# Use Cases 
1. Coin List.
2. Single Coin Details.


# Steps to follow

## 1. Setting up Project Structure (Folders and Packages)
### common Package
network request and constants
### data Package
api and data sources (remote server) 
### di Package
Dependency injection
### domain Package
business logic
### presentation Package
Contains all ui folders for theme, use-cases jetpack components, activities 

## 2. Implementing APIs and Models
add api interface in data > remote > CoinPaprikaApi.kt
where u define the functions and routes u wanna access from the api.
get all coin list 
and get coin details 
create a dto data class, the info about the coin received from the api. and create a function to convert our dto to coin class format
but however we don't want to display all these data in our app, so we create a Coin model data class
(revise again)
## 3. Creating the repository
in domain layer we create the interface for our api and contains the functions coin repo should have for each api request we have. (Fake repo to test and simulate the behaviour of our api)
we created the both repositories of data and domain. now do next step.
## 4. Implementing the Use Cases
these use cases will use these repo to access our apis and past the info to the viewmodels
go to domain > Use cases > get_coins > GetCoinsUseCase.kt class
invoke function with loading and error handling 
## 5. Setting up dependency injection
it helps us making our repositories replaceable. it is basically an object used to represent objects and avoid making them hardcoded. easy to test fake dependencies/objects.
using dagger mosule and hilt install in and singleton components. 
create di > AppModule object 
create CoinApplication.kt and add it to manifest, name = CoinApplication.kt 
## 6. Implementing the ViewModels
inside the presentation folder,
implement Get Coins and Coin details viewmodels 
## 7. Coin list screen
create the composible of the screen. 
## 8. Coin detail screen
create the composible of the screen. 

# Resources 
- [Philipp Lackner](https://www.youtube.com/channel/UCKNTZMRHPLXfqlbdOI7mCkg)
- [Dagger](https://dagger.dev/) 
- [Retrofit](https://square.github.io/retrofit/)
- [Dependency Injection](https://developer.android.com/training/dependency-injection)


