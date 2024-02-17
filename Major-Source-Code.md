This page includes any major source code from our files
# Using Credentials to login to the dashboard
The user enters their login information (done on the login page) and the app then connects to the data base to check if it is correct.
This is the code used in the login page to check if the username and password are correct.


				// Perform login action
				if (login(username, password)) {	                	
					cardLayout.show(cardPanel, "dashBoard");
				} else {
					JOptionPane.showMessageDialog(LoginPage.this, "Login failed. Please try again.");
				}

				// Clear the fields after checking
				setUsername("");
				setPassword("");

This is the method in the DatabaseHandler file to connect with the database.

` public boolean authenticateUser(String username, String password) {`
        `String path = "jdbc:sqlite:database/UserCredentials.db";`
        `String query = "SELECT * FROM UserCred WHERE username = ? AND password = ?;";`

        `try (Connection conn = DriverManager.getConnection(path);`
        		
            `PreparedStatement pstmt = conn.prepareStatement(query)) {`
            `pstmt.setString(1, username);`
            `pstmt.setString(2, password);`

            `ResultSet resultSet = pstmt.executeQuery();`

            `// If a row with the given username and password exists, the user is valid`
            `return resultSet.next();`
        `} catch (SQLException e) {`
            `e.printStackTrace();`
            `return false;`
        `}`
    `}`

