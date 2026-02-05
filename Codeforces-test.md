Make a file `test.txt` in same dir where neovim is opened. Paste your [codeforces](https://codeforces.com) testcase input there.  
Now `<leader>xv` will run the current cpp file and show the output using that `test.txt` as input.

*Following feature is supported only in v2 branch. (I currently use)*
(here you need to use `input.txt` instead of `test.txt`. Better name right?)

To see diff between your output and correct output, make a file `output.txt`. Paste the correct output there.  
Now `<leader>xv` will also show if test passed followed by the diff like this  
<img width="171" height="234" alt="image" src="https://github.com/user-attachments/assets/d1b7fd1c-cecc-4f7b-a5bc-0c65dde943ad" />

**BUT** it needs a cp_test (takes program output as stdin and expected output file path as first argument) command available in your system. Now you may think of inbuilt GNU diff but it wasn't suitable to diff [codeforces](https://codeforces.com) testcase formats.

Here is a good rust program to this diff.
```rust
use std::{cmp::max, fs, io::Read};

mod colors {
    pub const RED_BOLD: &str = "\x1b[1;31m";
    pub const RED: &str = "\x1b[31m";
    pub const GREEN_BOLD: &str = "\x1b[1;32m";
    pub const GREEN: &str = "\x1b[32m";
    pub const RESET: &str = "\x1b[0m";
}
fn print_diff(output: &[&str], correct: &[&str]) {
    for i in 0..max(output.len(), correct.len()) {
        let output_line = output.get(i).map(|s| *s).unwrap_or("-");
        let correct_line = correct.get(i).map(|s| *s).unwrap_or("-");
        if output_line != correct_line {
            println!(
                "{}| {}{output_line} {}{correct_line}",
                i + 1,
                colors::RED_BOLD,
                colors::RESET,
            );
        } else {
            println!(
                "{}| {}{output_line}{}",
                i + 1,
                colors::GREEN,
                colors::RESET
            );
        }
    }
}
fn main() {
    let correct_filename = std::env::args()
        .nth(1)
        .expect("Expected output file provided as argument");

    let correct = fs::read_to_string(&correct_filename)
        .expect(&format!("Cannot read {correct_filename} file"));
    let correct: Vec<&str> = correct
        .split('\n')
        .map(|s| s.trim())
        .filter(|s| s.len() != 0)
        .collect();

    let mut output = String::new();
    std::io::stdin().read_to_string(&mut output).unwrap();
    let output: Vec<&str> = output
        .split('\n')
        .map(|s| s.trim())
        .filter(|s| s.len() != 0)
        .collect();

    if output == correct {
        println!("{}Passed!{}", colors::GREEN_BOLD, colors::RESET);
    } else {
        println!("{}Failed{}", colors::RED, colors::RESET);
    }
    print_diff(&output, &correct);
}
```
Now chatGPT according to your OS to compile and make it a system command, accessible from anywhere. It's easy with rust. Trust me!  
*Obviously, I don't have rights to publish this binary in any repository*
### Using Competitive companion
Compile the following and make the binary a command, as done before.
```rust
use std::fs;
use std::io::{Read, Write};
use std::net::{TcpListener, TcpStream};

use serde_json::{Value, from_str};

fn handle_client(mut stream: TcpStream) {
    let mut buffer = [0; 2048];
    if let Ok(size) = stream.read(&mut buffer) {
        let request = String::from_utf8_lossy(&buffer[..size]);
        let response = "HTTP/1.1 200 OK\r\nContent-Length: 0\r\nConnection: close\r\n\r\n";
        let _ = stream.write_all(response.as_bytes());

        if let Some(body_start) = request.find("\r\n\r\n") {
            let data: Value = from_str(&request[body_start + 4..]).expect("Wrong response format. Missing body start");
            let tests = &data["tests"].as_array().expect("Wrong response format. Missing tests field")[0];
            fs::write("input.txt", tests["input"].as_str().expect("Wrong response format. Missing input field")).unwrap();
            fs::write("output.txt", tests["output"].as_str().expect("Wrong response format. Missing output field")).unwrap();
        }
    }
}

fn main() {
    let listener = TcpListener::bind("127.0.0.1:10043").expect("Could not bind to port 10043");
    println!("Listening for Competitive Companion on port 10043...");

    for stream in listener.incoming() {
        match stream {
            Ok(s) => handle_client(s),
            Err(e) => eprintln!("Connection failed: {}", e),
        }
    }
}
```
Now before a contest run `your_command&` once (in same directory where the codes will be) and all set! Now when you will click on browser + icon, Your input.txt and output.txt will be updated.