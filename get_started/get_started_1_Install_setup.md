# Getting Started > Installation & Set-Up

In this guide, you will install and set-up the formsMD script as well as learn how you can use it.

## Install

### Linux

1. Clone the git repository using `git clone https://github.com/0yqc/formsMD/`
   1. You need `git` installed for this to work, install `git` via `sudo apt install git`
2. (optional) Change your working directory to formsMD using `cd ./formsMD`, this is recommended, as further commands in this guide exspects that.
3. That's it! Now additional compiling, etc. needed.

## Run

### Linux

> Tip: You can always execute `python ./core_convert/main.py --help` to get help about command line arguments.

Execute the python script in `/core_convert/main.py` to run the script, these are the command line arguments:

- `-i`, `--inp` or `--input` sets the path to the input file, this is the .fmd file
- `-o`, `--out` or `--output` sets the output directory, where the generated HTML, CSS & JS files will be inserted.
- `-a` or `--assets` sets the path to the assets directory, where there are necessary assets for the script. This assets folder is normally located in `formsMD/core_convert/assets/`

## Example

In this repository there is an example input file at `./input.fmd` and an example output folder at `./output/`, so the command to regenerate the output would be:

```shell
python ./core_convert/main.py --input ./input.fmd --output ./output/ --assets ./core_convert/assets/
```