```
img = np.asarray(ds.iloc[0]['ImageData']).reshape(maxSize)

# lets first visualize what the daisy descripto looks like
features, img_desc = daisy(img,step=45, radius=15, rings=3, histograms=5, orientations=8, visualize=True)
```
This results in a 3D feature array. The specifics are given in the url below under descs

http://scikit-image.org/docs/dev/api/skimage.feature.html#skimage.feature.daisy
