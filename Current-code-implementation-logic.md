# Current code implementation logic

On Zhenfeng's side:
[[image]](https://raw.githubusercontent.com/xianglinyang/tensorboardVis/master/Overall%20structure.png)

On Tensorboard side
1. Tensorboard prepare data via normal UMAP approach. Currently use MNIST dataset. Sample only 500 data.
2. In `data.ts`, function `projectUmap` will collect `sampledIndices` and then send original high dimensional data(X) and metadata(the label, Y) to DeepView side.
3. After getting response(including 2D data(X') and background(bg, in Base64 form)), use X' to update low dimensional representation of original dataset, and send bg back to `stepCallback` function.
4. In `vz-projector-projection-panel.ts`, function `runUmap` will get the callback `bg`, and notify the projector via function `this.projector.notifyProjectionPositionsUpdated(bg);`
5. In `vz-projector.ts`, function `notifyProjectionPositionsUpdated` will get notified and send `bg` to `this.projectorScatterPlotAdapter.notifyProjectionPositionsUpdated(bg);`
6. In `projectorScatterPlotAdapter.ts`, function `notifyProjectionPositionsUpdated` will get notified and update `scatterPlot.ts`'s `scene`(temporarily changed to public), so that add `bg` as background.

On Deepview side
1. In `server.py`, after getting original high dimensional data(X) and metadata(the label, Y), prepare the data in numpy form, and send to `demo_tensorboard.py`
2. In `demo_tensorboard.py`, data is generally perpared similarly as demo0, except changes the model to a MLP to speed up computing time. Data then computed normally by `Deepview.py`
3. In `Deepview.py`, there are two changes:
   > * In function `compute_grid`, change `h = np.clip(h*1.2, 0, 1)` to `h = np.clip(h*0.25, 0, 1)`
   > * Save the background in cls_view.png without axis,legend, etc.
4. Send back the low dimensional data and background back to Tensorboard side.

Issues to be solved:
Tensorboard side:
* Background not zoomable
* Background's color does not corresponding to data's
* Revert `scatterPlot.ts`'s `scene` to be private
* Tensorboard's plugin now not responsive after updating.
* Optimize Tensorboard's waiting page(when wait for Deepview's response)
* Stretch of background 

Deepview side:
* Try to omit the step of saving background. Try to return its base64 value directly
* Delete os interaction in Deepview(e.g, show high dimensional data when click)

Features to be implemented:
* Change MLP to a deeper NN network which contain GAP layer
* Change MNIST dataset to CIFAR10 dataset, or other more complex one
* Support feature of showing training process of the model. E.g, support the feature of "stable" UMAP
* (More complex) Support annimation on Tensorboard side for showing changes in different iterations