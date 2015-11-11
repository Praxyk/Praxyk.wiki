One of Praxyk's primary features is its Prediction-on-Demand capability. Various pre-trained machine learning services are provided out of the box. All of this functionality is implemented inside the containers in a C++ library and passed up to Python through SWIG. Internal to the containers, each of these functions can be accessed as follows:

## Optical Character Recognition (OCR)

The OCR functionality uses the Tesseract OCR library, with pre-trained data combined with training from our own handwriting. To access it, run Python and run the following:

```
import praxyk
img_string = praxyk.get_string_from_image("img.jpg")
```

A Python RuntimeError will be thrown if the file does not exist or if the underlying libraries do not recognize the file as an image.

A multi-threaded version of this function exists as well and can be used as follows.

```
import praxyk
img_vec = praxyk.string_vector()
img_vec.push_back("img1.jpg")
img_vec.push_back("img2.jpg")
img_vec.push_back("img3.jpg")
img_vec.push_back("img4.jpg")
img_strings = praxyk.get_strings_from_images(img_vec)
```

Note that this function takes in a praxyk.string_vector() and not a standard Python list.

## Spam Detection

Spam detection is done through the MLPack library. The exposed functionality takes in a string and returns the chance (0.0-1.0) that the string is a spam message. To access it, run Python and run the following:

```
import praxyk
spam_chance = praxyk.get_spam_chance(msg)
```

## Facial Feature Recognition

Facial feature recognition is done through OpenCV and CLandmark. The exposed functionality takes in a filename to an image and returns a list of coordinates for different features in each face. The return value is a JSON-parseable string. To access it, run Python and run the following:

```
>>> import praxyk
>>> print praxyk.get_facial_data("Images/Jackie_Chan_0010.jpg")
[
  {
    "mouth-lower": [
      121, 
      167
    ], 
    "brow-lc": [
      150, 
      103
    ], 
    "chin": [
      121, 
      190
    ], 
    "brow-lr": [
      135, 
      103
    ], 
    "dimensions": [
      116, 
      116
    ], 
    "mouth-corner-r": [
      103, 
      155
    ], 
    "mouth-corner-l": [
      138, 
      161
    ], 
    "nose-tip": [
      121, 
      141
    ], 
    "brow-rr": [
      86, 
      100
    ], 
    "head": [
      66, 
      66
    ], 
    "ear-l": [
      167, 
      147
    ], 
    "canthi-lr": [
      138, 
      112
    ], 
    "nose-r": [
      106, 
      138
    ], 
    "nose-l": [
      132, 
      141
    ], 
    "brow-rc": [
      97, 
      97
    ], 
    "ear-r": [
      74, 
      147
    ], 
    "canthi-ll": [
      155, 
      115
    ], 
    "brow-rl": [
      109, 
      97
    ], 
    "nose-root": [
      124, 
      109
    ], 
    "canthi-rr": [
      92, 
      109
    ], 
    "mouth-upper": [
      121, 
      158
    ], 
    "canthi-rl": [
      109, 
      109
    ]
  }
]
```