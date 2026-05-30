# bcd-test-app

This is a simple Java web application created to test JNDI lookups within a Jakarta EE environment.

## Purpose

The main purpose of this application is to verify that a JNDI resource named `java:global/bcd-webapp/Cal` can be successfully looked up from this web application. This is useful for debugging and testing interactions between different Java EE components deployed on the same application server.

## Components

*   **`test` Servlet**: A simple servlet mapped to the `/test` URL. When accessed, it performs a JNDI lookup for `java:global/bcd-webapp/Cal` and prints the result to the server console.

## How to Build and Run

1.  **Build the project:**
    ```bash
    mvn clean install
    ```
    This will produce a `bcd-testapp.war` file in the `target` directory.

2.  **Deploy the WAR file:**
    Deploy the generated `bcd-testapp.war` file to your Jakarta EE compatible application server (e.g., WildFly, GlassFish).

3.  **Access the servlet:**
    Once deployed, you can access the servlet at the following URL:
    [http://localhost:8080/bcd-testapp/test](http://localhost:8080/bcd-testapp/test)

    Check the server logs to see the output of the JNDI lookup.

---

# bcd-test-app (Sinhala)

මෙය Jakarta EE පරිසරයක් තුළ JNDI lookups පරීක්ෂා කිරීම සඳහා නිර්මාණය කරන ලද සරල Java වෙබ් යෙදුමකි.

## අරමුණ

මෙම යෙදුමේ ප්‍රධාන අරමුණ වන්නේ `java:global/bcd-webapp/Cal` ලෙස නම් කර ඇති JNDI සම්පතක් මෙම වෙබ් යෙදුමෙන් සාර්ථකව lookup කළ හැකිදැයි තහවුරු කර ගැනීමයි. එකම යෙදුම් සේවාදායකයේ (application server) යොදවා ඇති විවිධ Java EE සංරචක අතර අන්තර්ක්‍රියා නිදොස් කිරීම (debugging) සහ පරීක්ෂා කිරීම සඳහා මෙය ප්‍රයෝජනවත් වේ.

## සංරචක (Components)

*   **`test` Servlet**: `/test` URL එකට සම්බන්ධ කර ඇති සරල servlet එකකි. එයට පිවිසි විට, එය `java:global/bcd-webapp/Cal` සඳහා JNDI lookup එකක් සිදු කර ප්‍රතිඵලය සේවාදායක කොන්සෝලයේ (server console) මුද්‍රණය කරයි.

## සාදාගන්නා සහ ක්‍රියාත්මක කරන ආකාරය (Build and Run)

1.  **ව්යාපෘතිය Build කරන්න:**
    ```bash
    mvn clean install
    ```
    මෙය `target` ෆෝල්ඩරය තුළ `bcd-testapp.war` ගොනුවක් සාදනු ඇත.

2.  **WAR ගොනුව Deploy කරන්න:**
    සාදන ලද `bcd-testapp.war` ගොනුව ඔබගේ Jakarta EE-අනුකූල යෙදුම් සේවාදායකයේ (උදා: WildFly, GlassFish) deploy කරන්න.

3.  **Servlet එකට පිවිසෙන්න:**
    Deploy කළ පසු, ඔබට පහත URL එකෙන් servlet එකට පිවිසිය හැක:
    [http://localhost:8080/bcd-testapp/test](http://localhost:8080/bcd-testapp/test)

    JNDI lookup හි ප්‍රතිදානය බැලීමට සේවාදායක ලඝු-සටහන් (server logs) පරීක්ෂා කරන්න.
