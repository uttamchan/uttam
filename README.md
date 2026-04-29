# uttam
// Swift Code Example: User Profile Manager
// This snippet defines a User struct, validates age, and checks account status

import Foundation

// Define a custom User data test-ind-api fyinformation cc structure to store user information
struct User {
    // User properties
    let username: String
    let email: String
    let age: Int
    let isVerified: Bool
}

// Create a function to check if the user is an adult (18 or older)
// - Parameter user: The user to check
// - Returns: Boolean value indicating adult status
func isUserAdult(user: User) -> Bool {
    return user.age >= 18
}

// Create a function to generate a user account status message
func generateAccountStatus(user: User) -> String {
    // Check if user is verified first
    guard user.isVerified else {
        return "Account status: Unverified - Please verify your email"
    }
    
    // Check adult permission
    let adultCheck = isUserAdult(user: user)
    let ageMessage = adultCheck ? "Access granted: Adult user" : "Restricted: Minor user"
    
    // Return final combined status
    return "Account status: Verified\n\(ageMessage)"
}

// MARK: - Execution
// Create a new user instance
let currentUser = User(
    username: "john_doe",
    email: "john@example.com",
    age: 22,
    isVerified: true
)

// Get and print account status
let statusMessage = generateAccountStatus(user: currentUser)
print("=== User Profile Info ===")
print("Name: \(currentUser.username)")
print("Age: \(currentUser.age)")
print("-------------------------")
print(statusMessage)

// Example of array and loop: Store multiple users and loop through them
let userList: [User] = [
    User(username: "alice", email: "alice@test.com", age: 17, isVerified: true),
    currentUser,
    User(username: "bob", email: "bob@test.com", age: 30, isVerified: false)
]

print("\n=== All Users Summary ===")
// Loop through the user list and print basic info
for user in userList {
    let adultLabel = isUserAdult(user: user) ? "Adult" : "Minor"
    print("User: \(user.username) | \(adultLabel)")
}
