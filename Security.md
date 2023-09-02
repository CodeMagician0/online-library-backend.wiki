Authentication & Authorization are provided by Spring Security framework + JWT
[Code reference](https://github.com/bezkoder/spring-boot-spring-security-jwt-authentication)

Currently, there are only two roles in this application (i.e., USER & ADMIN). To authorize user access, there are two changes that need to be made:
1. add **requestMatchers** in [WebSecurityConfig](https://github.com/CodeMagician0/online-library-backend/blob/dev/src/main/java/com/codemagician/onlinelibrary/config/WebSecurityConfig.java) to match the URL path you want to secure
```java
http.csrf(csrf -> csrf.disable())
            .exceptionHandling(exception -> exception.authenticationEntryPoint(unauthorizedHandler))
            // with no session, every requests from clients need to attach token to the header
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth ->
                auth.requestMatchers("/api/books/secure/**").authenticated()
                      .requestMatchers("/api/reviews/secure/**").authenticated()
                      .anyRequest().permitAll());
```
2. Limit access to specific roles on API in the controllers
```java
@PutMapping("/secure/checkout")
@PreAuthorize("hasRole('USER') or hasRole('ADMIN')")
public  ResponseEntity<BookVO> checkoutBook(@RequestParam Long bookId) {
    String username = jwtUtils.getUsernameFromJwtToken();
    BookVO book = bookService.checkoutBook(username, bookId);

    return ResponseEntity.ok(book);
}
```