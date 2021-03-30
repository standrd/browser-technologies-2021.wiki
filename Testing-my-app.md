# Testing my app
Across different browsers & for accessibility

## Keyboard accessibility
### Main flow: setting up a photo album
![keyboard only photo album](https://media2.giphy.com/media/rsAmKH9NJ8THTBuPAf/giphy.gif)

The accessibility with keyboard to build a photo album from scratch is good. As visible from the GIF, there are no big 'detours' when navigating with keyboard to reach the end goal.

### Editing an existing album
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/accessible/keyboard-2.gif?raw=true" height="400"/>

## Testing different browsers & devices
I will test my app in different browsers on different devices. To test it, I will define 3 different goals and try to achieve them on all different devices.

**Goals:**
1. Create an album
2. Sort/reorder images
3. View images in a carousel/slideshow

### Desktop: Chrome
#### 1. Create an album
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/desktop-chrome/1-create.gif?raw=true" height="400"/>

#### 2. Sort/reorder images
Enhancement is drag & drop. Functionality is available, so buttons are removed and drag & drop can be used to order images.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/desktop-chrome/2-reorder.gif?raw=true" height="400"/>

#### 3. View images in a carousel/slideshow
Javascript is available, so buttons are added below the carousel to perform actions.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/desktop-chrome/3-carousel.gif?raw=true" height="400"/>

### Desktop: Firefox
#### 1. Create an album
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/desktop-firefox/1-create.gif?raw=true" height="400"/>

#### 2. Sort/reorder images
Enhancement is drag & drop. Functionality is available, so buttons are removed and drag & drop can be used to order images.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/desktop-firefox/2-reorder.gif?raw=true" height="400"/>

#### 3. View images in a carousel/slideshow
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/desktop-firefox/3-carousel.gif?raw=true" height="400"/>

### Mobile: Android / Chrome
#### 1. Create an album
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/android-chrome/1-create.gif?raw=true" height="400"/>

#### 2. Sort/reorder images
Drag and drop is not supported, so there is a separate button to navigate to a page that supports reordering images using buttons. Javascript does support promises here, so there is no page refresh when ordering.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/android-chrome/2-reorder.gif?raw=true" height="400"/>

#### 3. View images in a carousel/slideshow
Javascript is supported, so buttons are added and pleasant functionality is there.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/android-chrome/3-carousel.gif?raw=true" height="400"/>

### Mobile: iOS / Safari
#### 1. Create an album
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/ios-safari/1-create.gif?raw=true" height="400"/>

#### 2. Sort/reorder images
Drag and drop is not supported, so there is a separate button to navigate to a page that supports reordering images using buttons. Javascript does support promises here, so there is no page refresh when ordering.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/ios-safari/2-reorder.gif?raw=true" height="400"/>

#### 3. View images in a carousel/slideshow
Javascript is supported, so buttons are added and pleasant functionality is there.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/ios-safari/3-carousel.gif?raw=true" height="400"/>

## Disabling core browser features: JS & CSS
In this step, I will try to achieve the same goals as above, while disabling some core browser functionalities.

### Disabling Javascript
#### 1. Create an album
No issues creating the album at first, however for every upload/deletion, the page has to be refreshed.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/no-js/1-create.gif?raw=true" height="400"/>

#### 2. Sort/reorder images
Sorting works with page refreshes as well, as there is no javascript to perform the requests. The form actions handle the requests with POST.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/no-js/2-reorder.gif?raw=true" height="400"/>

#### 3. View images in a carousel/slideshow
There is no javascript, so no buttons are shown. Instead, there is now a scrollbar.

<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/no-js/3-carousel.gif?raw=true" height="400"/>

### Disabling Javascript & CSS
#### 1. Create an album
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/no-css/1-create.gif?raw=true" height="400"/>

#### 2. Sort/reorder images
Sorting works, but is not that usable. But the core functionality works.
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/no-css/2-reorder.gif?raw=true" height="400"/>

#### 3. View images in a carousel/slideshow
There is no javascript, so images are just stacked underneath eachother.
<img src="https://github.com/StanBankras/browser-technologies-2021/blob/master/img/no-css/3-carousel.gif?raw=true" height="400"/>
