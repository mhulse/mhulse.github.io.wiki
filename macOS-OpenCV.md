TL;DR from [Install OpenCV 3 on macOS with Homebrew (the easy way)](http://www.pyimagesearch.com/2016/12/19/install-opencv-3-on-macos-with-homebrew-the-easy-way/)

```bash
# Install Python 2.7 and 3.x:
$ brew install python python3

# Add the homebrew/science repository to the set of packages we are tracking:
$ brew tap homebrew/science

# Installing OpenCV 3 with Python 3 bindings via Homebrew:
$ brew install opencv3 --with-contrib --with-python3 --HEAD
```