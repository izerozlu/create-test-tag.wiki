# JavaScript Create Test Tag Script

This is a JavaScript script that automates the process of creating and pushing Git tags for a repository based on certain conditions.

**Note: This documentation is generated with ChatGPT, an AI language model developed by OpenAI.**

## Prerequisites

Before using this script, ensure that you have the following prerequisites:

1. Node.js installed on your system.
2. Git installed and properly configured.

## Getting Started

1. Copy the provided JavaScript code into a file named `create_test_tag.js`.
2. Open your terminal or command prompt and navigate to the directory containing the `create_test_tag.js` file.

## How the Script Works

The script uses Node.js `child_process` module to execute Git commands from within the script. It follows the steps below:

1. It first checks for the presence of a command-line argument `--type`, which can be used to specify the type of the tag. If no `--type` argument is provided, it defaults to `'test'`.

2. It finds the current branch name using the `git branch --show-current` command and then calls the [`grepTagNames`](https://github.com/izerozlu/create_test_tag/blob/3189a7cb38d2286fbf5b06fc502724bdbe82cf6d/create_test_tag.js#L39) function.

3. The [`grepTagNames`](https://github.com/izerozlu/create_test_tag/blob/3189a7cb38d2286fbf5b06fc502724bdbe82cf6d/create_test_tag.js#L39) function searches for existing tags that contain the current branch name using the `git tag | grep {currentBranch}` command. It then extracts the maximum tag number from these tags (tags follow the format `type_branch_number`, e.g., `test_feature_1`) and increments it by 1.

4. If no existing tags are found for the current branch, it assumes that this is the first tag and sets the tag number to 1.

5. The [`createAndPushTag`](https://github.com/izerozlu/create_test_tag/blob/3189a7cb38d2286fbf5b06fc502724bdbe82cf6d/create_test_tag.js#L9) function is responsible for creating and pushing the tag to the remote repository. It uses the `git tag {tagName}` command to create the tag and then `git push origin {tagName}` to push it to the remote repository.

6. The script executes these steps and logs the progress and results to the console.

## Usage

To use the script, run the following command in your terminal:

```bash
node create_test_tag.js
```

If you want to specify the type of the tag, you can provide the --type argument:

```bash
node create_test_tag.js --type feature
```

This will create and push tags in the format {type}_{currentBranch}_{number}, e.g., feature_my-feature-branch_2.

## Example

Suppose you have a Git repository with a branch named `my-feature-branch`, and you want to create a new tag. You can use the script as follows:

```bash
node create_test_tag.js --type feature
```

The script will search for existing tags for the my-feature-branch, find the latest tag number (e.g., 1), and create a new tag named feature_my-feature-branch_2. It will then push this tag to the remote repository.

## Notes

- Make sure to be cautious while running this script, especially in a production environment, as it involves Git commands that affect the repository.

- Always review the changes and tag names before pushing them to the remote repository.

- This script is designed for simple use cases and might need modifications to suit your specific requirements.

## License

This script is provided under the [MIT License](https://opensource.org/licenses/MIT).
