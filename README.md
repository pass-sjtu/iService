# iService

iService is a research project that uses static analysis to audit how AppleOS system services validate interprocess communication (IPC) inputs before performing privileged operations.

The method uses type propagation to resolve Objective-C calls, then traces data dependencies between IPC inputs and sensitive operations. It examines the validation and authorization checks along those paths to identify potential confused-deputy issues for review.

## Publication

Yizhuo Wang, Yikun Hu, Xuangan Xiao, and Dawu Gu. *iService: Detecting and Evaluating the Impact of Confused Deputy Problem in AppleOS*. Annual Computer Security Applications Conference (ACSAC), 2022. [Conference program](https://www.acsac.org/2022/program/final/s327.html)

## License

The project uses the [MIT License](LICENSE).
