# egg82.custom Package
This package contains classes that extend functionality to create automation for common tasks.

## CustomAtlasImage
This class handles automatically downloading (and storing, via the texture registry) images and, optionally, their XML atlases. You may also automatically split the images into rows and columns if you wish. It then allows you to control which "frame", or texture, the atlas image shows at any point. This is handy for sprite sheets or animation sheets.

## CustomButton
This class allows for easy button creation and handling. Like CustomAtlasImage, it downloads an image file and splits it. You then control which images are shown on different button states and what actions happen via observers.

## CustomImage
Like CustomAtlasImage, but without the atlas. It just downloads a single image and puts it on the screen. Useful for backgrounds and such.

## CustomTiledImage
This is for tile sheets. It downloads an image and allows you to split that image into rows and columns. The difference between this and CustomAtlasImage is that this class takes that image, shows the first texture it split off, and then multiplies it rows * columns times for a complete tile set (all specified by you, of course). It then allows you to control which texture is shown on all of these tiles (individually).