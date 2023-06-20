## LemLib

Path.jerryio can create path files that can be followed by LemLib's pure pursuit algorithm. To get started, you need to [create a path](making-a-path).

## Downloading

Once your path is created, you'll need to [download](Downloading-and-Uploading) it. Make sure that the format is set the LemLib.

[[/assets/lemlib-format.png]]

## Following the Path

Once you've downloaded the path file, put it on a microSD card, and insert it into the V5 brain. Then use LemLib's follow method to follow the path.

```cpp
void autonomous() {
    // file name: path.txt
    // timeout: 2000 ms
    // lookahead distance: 15 inches
    chassis.follow("path.txt", 2000, 15);
}
```

You can find a more detailed explanation of LemLib's pure pursuit [here](https://lemlib.github.io/LemLib/md_docs_tutorials_4_pure_pursuit.html).
