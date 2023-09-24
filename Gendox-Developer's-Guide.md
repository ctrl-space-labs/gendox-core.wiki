# Gendox Developer's Guide
> This guide helps both new and experienced people add to Gendox. We value your input!

## Quick reference
Here are the key steps to set up and submit a Pull Request (PR). Use this as a checklist after you learn the basics.

1. Fork [the Gendox repository](https://github.com/ctrl-space-labs/gendox-core) to your GitHub account and get the source locally using:
```
git clone https://github.com/<your_username>/gendox-core
cd ./gendox-core
```

2. Create a new branch where your work for the issue will go, e.g.:
```
git checkout -b fix-123 main
```
If an issue does not already exist, please [create it](https://github.com/ctrl-space-labs/gendox-core/issues). Trivial issues (e.g. typo fixes) do not require any issue to be created.

3. Build and run the tests:
```
mvn clean test install
```

4. Push your branch to your GitHub fork and make a pull request. Add the issue number with pr-NNNN in the pull request text. For example:
```
pr-12345: Fix a bug on Document update...
```

## Quick links
Here are links you'll likely use often when contributing to Gendox:
- [Issue tracker](https://github.com/ctrl-space-labs/gendox-core/issues)
- [Getting Started](https://github.com/ctrl-space-labs/gendox-core/wiki/Setup-and-Building)
- [Software Design Guidelines]

## Contributing
We welcome all contributions to Gendox, which is why we created this developer's guide. If you have more questions after reading this guide, the [Ctrl+Space Labs Community](https://discord.gg/jWes2urauW) is here to help new contributors.

## Code of conduct
Be aware that all activities on Gendox follow the [Gendox Code of Conduct](https://github.com/ctrl-space-labs/gendox-core/blob/main/CODE_OF_CONDUCT.md). This includes all tools used for Gendox development like mailing lists, issue trackers, GitHub, and so on. This means everyone should be open, thoughtful, and respectful, regardless of their role in the project.

