# Filtering

The static class `GdiPlusExtensions.Filters.Filters` defines a static extension method `Filter()` to apply a filter on that image.

```cs
public static void Filter(this Bitmap sourceImage, IFilterType filterType)
```

This library defines the following `IFilterType` types which you can use in this method

## ConvolutionFilter

`struct ConvolutionFilter` allows to define a kernel for linearly filtering a Bitmap image.

It already has the following two filters defined

```cs
public struct ConvolutionFilter
{
	public static ConvolutionFilter BoxBlur;
	public static ConvolutionFilter GaussianFilter;
}
```

Given a bitmap object, you can filter your image as follows:

```cs
Bitmap img1 = ...//Open image "img1"
img1.Filter(ConvolutionFilter.BoxBlur);//see showcase for img1 at the end of this wiki

Bitmap img2 = ...//Open Image "img2"
img1.Filter(ConvolutionFilter.GaussianFilter);//see showcase for img2 at the end of this wiki
```

## Median Filter and Bilateral Filter
These filters are defined as separate types and an object is needed to filter the images. These filters can be given parameters via their constructors as shown.

```cs
Bitmap img3 = ...//Open image img3
img3.Filter(new MedianFilter(){KernelSize = 7})//see showcase for img3 at the end of this wiki
```

The bilateral filter needs to be initialized via constructor to set its `SigmaSpace` and `SigmaColor` values as non-zero, as shown

```cs
Bitmap img4 = ...//Open image img4
img4.Filter(new BilateralFilter() {KernelSize=9, SigmaColor=50, SigmaSpace=40})//see showcase for img4 at the end of this wiki
```

# Showcasing images

For a given input image 

![Image in public domain](./Images/x.jpg)

These are the following dithered images obtained

### img1

![img1](./Images/FilteredImages/x-Box_Blur_Filter.png)

### img2

![img2](Images/FilteredImages/x-Gaussian_Blur_Filter.png)

### img3

![img3](Images/FilteredImages/x-Median_Filter.png)

### img4

![img4](Images/FilteredImages/x-Bilateral_Filter.png)