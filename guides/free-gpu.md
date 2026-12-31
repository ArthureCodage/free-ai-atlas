# Free GPUs: Kaggle and Google Colab

[Français](free-gpu.fr.md)

Kaggle Notebooks and Google Colab let you run code on a GPU in the cloud for free. You are not renting a machine: both services set limits and can change them. Limits below were checked in the official documentation on **2026-12-31**.

## Which one should you choose?

| | Kaggle Notebooks | Google Colab (free) |
|---|---|---|
| GPU | One Tesla P100 or two Tesla T4 | Varies; not guaranteed |
| GPU quota | 30 hours per week, sometimes more | Not published; varies |
| Longest session | 12 hours (9 hours on TPU) | At most 12 hours, depending on availability and usage |
| Saved files | Up to 20GB in `/kaggle/working` | The virtual machine is deleted; copy results elsewhere |
| Good for | Planned work that needs a known quota | Quick tests and notebooks stored in Google Drive |

**Start with Kaggle** if you want a quota you can plan around. Choose Colab for a short experiment or if you already work in Google Drive.

## Start on Kaggle

1. Sign in to [Kaggle](https://www.kaggle.com/code) and create a notebook.
2. In the notebook settings, open **Session options** and choose a GPU under **Accelerator**. If no GPU is offered, check whether your account still needs to be verified.
3. Run the [GPU check](#check-the-gpu) below.
4. Write the files you want to keep to `/kaggle/working`.
5. Use **Save Version**, then **Save & Run All** for a long job. It runs the whole notebook again in a separate session.
6. Stop the interactive session when you finish.

## Start on Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and create a notebook.
2. Choose **Runtime > Change runtime type**, then select a GPU.
3. Run the GPU check below.
4. Download your results or copy them to Google Drive before the session ends.
5. Choose **Runtime > Disconnect and delete runtime** when you finish.

## Check the GPU

Run this in a notebook cell:

```python
!nvidia-smi
```

The output shows the GPU model and its memory. If the command fails, no GPU is attached to the session.

## Make the quota last

- Prepare and test your code on CPU, then turn on the GPU.
- Do not use a GPU for pandas or scikit-learn: Kaggle notes that they do not benefit from it.
- On Kaggle, stop the session yourself. Closing the tab leaves it running until the idle timeout, and that time counts toward your quota.
- Do not rely on an exact idle timeout. Kaggle's documentation gives 20 minutes on one page and 60 minutes on another.
- On Kaggle, use **Quick Save** to save your work without running the notebook again.
- Save checkpoints during long training jobs so you can resume after a disconnection.

## Rules and privacy

- Free Colab runtimes do not allow remote control such as SSH, or working mainly through a web interface instead of the notebook. An image generator with its own web UI can therefore be stopped without warning.
- Colab also prohibits using several accounts to get around its limits.
- Neither service is suitable for hosting an app or an API.
- Your code and data run on the provider's servers. Do not upload secrets or confidential data, and check a notebook's visibility before sharing it.
- Mounting Google Drive in Colab gives the notebook's code access to your Drive files. Only do this with code you trust.

## Official sources

- [Kaggle: efficient GPU usage](https://www.kaggle.com/docs/efficient-gpu-usage)
- [Kaggle: notebooks and technical specifications](https://www.kaggle.com/docs/notebooks)
- [Google Colab FAQ](https://research.google.com/colaboratory/faq.html)

To run models on your own computer instead, see the [hardware recommendations](hardware-recommendations.md).
