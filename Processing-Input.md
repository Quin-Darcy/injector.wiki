This program is designed to be a command line tool. As such, it requires the user to input several arguments in order to perform the injection. The arguments required by the user are as follows:
* **Process name** (Optional) or **PID** (Optional): The process name is a string or substring of the target process name. The PID is the ID of the target process. One of these must be specified but both cannot be supplied.
* **Path to the DLL** (Required): This is the file path to the DLL which is to be injected into the target process.
* **Path to the Log** (Optional): This is the file path where the injector will store its logs. If nothing is supplied it defaults to storing the logs in the current directory with the name `injector.log`.

In order to validate the user's input, we use the Rust [clap](https://docs.rs/clap/latest/clap/) library. Implementing this required initializing a struct in which we define the arguments supplied by the user:
```rust
#[derive(Parser, Default, Debug)]
#[command(name = "injector")]
#[command(author = "Quin Darcy")]
#[command(version = "0.1.0")]
#[command(
    help_template = "\n{name}\n{author}\nVersion: {version}\n{about}\n\n{usage-heading} {usage} \n\n {all-args} {tab}\n\n"
)]
#[command(about, long_about = None)]
/// A classic DLL injector written in Rust
struct Cli {
    #[arg(short = 'n', long = "process_name")]
    /// The name of the process to inject into
    process_name: Option<String>, 
    
    #[arg(short, long)]
    /// The PID of the process to inject into
    pid: Option<u32>,

    #[arg(short, long)]
    /// The path to the DLL to inject
    dll_path: Option<String>,

    #[arg(short, long)]
    /// The path to the log file
    log_path: Option<String>,
}
```
We specify details through the commands and doc comments. To actually validate the arguments, we provide an implementation for the `Cli` struct. [See lines 79-169](https://github.com/Quin-Darcy/injector/blob/6f72cbdd2271d153e953acae100aa88a5d2eba96/src/main.rs#L97-L169).

This is the initial stage of the input validation where we perform simple checks like whether or not the given file path exists, if the user has supplied the arguments required, etc. The second stage of input validation occurs within [main](https://github.com/Quin-Darcy/injector/wiki/main()) - see [this code snippet](https://github.com/Quin-Darcy/injector/blob/6f72cbdd2271d153e953acae100aa88a5d2eba96/src/main.rs#L821-L965). During this stage, we are checking for architecture compatibility between the provided DLL and the target process and if the target process is running.   