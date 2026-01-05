Make a file `test.txt` in same dir where neovim is opened. Paste your [codeforces](https://codeforces.com) testcase input there.  
Now `<leader>xv` will run the current cpp file and show the output using that `test.txt` as input.

*Following feature is supported only in v2 branch. (I currently use)*

To see diff between your output and correct output, make a file `output.txt`. Paste the correct output there.  
Now `<leader>xv` will also show if test passed followed by the diff like this  
<img width="171" height="234" alt="image" src="https://github.com/user-attachments/assets/d1b7fd1c-cecc-4f7b-a5bc-0c65dde943ad" />

**BUT** it needs a cp_test (takes program output as stdin and expected output file path as first argument) command available in your system. Now you may think of inbuilt GNU diff but it was suitable to diff [codeforces](https://codeforces.com) testcase formats.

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
make a file at `/usr/local/bin/cph` with the following content (Make sure you have python installed or port this code to another language using AI)
```python
#!/usr/bin/env python
import http.server, json

class Handler(http.server.BaseHTTPRequestHandler):
    def do_POST(self):
        content_length = int(self.headers['Content-Length'])
        data = json.loads(self.rfile.read(content_length))
        
        test = data['tests'][0]
        with open(f"input.txt", "w") as f:
            f.write(test['input'])
        with open(f"output.txt", "w") as f:
            f.write(test['output'])
        print(f"Created files for {data['name']}")

http.server.HTTPServer(('127.0.0.1', 10043), Handler).serve_forever()
```
Now before a contest run `cph&` once (in same directory where the codes will be) and all set! Now when you will click on browser extension, Your test.txt and output.txt will be updated.