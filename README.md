# Rest Server Rust

A simple RESTful API implementation having GET, POST, PUT and DELETE methods with the [Warp](https://crates.io/crates/warp) web server framework.

### Setup guide

To run the project locally:

1. Install **rustup** ([instructions here](https://www.rust-lang.org/tools/install))
2. Add **clippy** `rustup component add clippy`
3. Add **rustfmt** `rustup component add rustfmt`
4. Clone this repo `git clone https://github.com/yuvimittal/rest-rust-server.git`
5. Run `cd rest-rust-server`
6. Run `cargo run`
7. Run tests with `cargo test`
8. You can lint the code with `cargo clippy` and format it with `cargo fmt`
9. Use `cargo build --release` to generate a binary


### Available routes

List of API routes:

* http://localhost:8080/games - GET, POST
* http://localhost:8080/games/:id - PUT, DELETEzx

### Testing RESTful API

You can test this with a popular REST testing tool like [Postman](https://www.getpostman.com/) or [Insomnia](https://insomnia.rest).
