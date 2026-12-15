# Why two SSD300 exports disagreed

When I ran my SSD300 implementation on an Intel NPU, the raw box offsets differed from the CPU output by about 14% in relative L2 norm. I compared intermediate activations to find where the outputs began to diverge.

## Two boundaries to inspect

1. **Pooling.** A 75 × 75 activation map needs 38 × 38 outputs. After ReLU, padding the right and bottom with one zero before ordinary 2 × 2 max pooling preserves the last row and column. Making that boundary explicit reduced the discrepancy to about 7.2%.
2. **Normalization.** The error was about 0.026% immediately before the first L2 normalization and 7.21% after it. I multiplied the activations by 32 before normalization to increase the magnitude of small values before squaring. The export uses an epsilon floor, so values near zero still deserve separate tests.

## Reproducing the check

Run [npu_check.py](https://github.com/kimseoungyun/CV_ObjectDetection/blob/main/npu_check.py) with OpenVINO and an Intel NPU. It compares unmodified PyTorch CPU outputs with the exported model on four synthetic inputs. The largest relative error across both heads was **0.102%** on my laptop with seed 42 and randomly initialized weights.

The initial debugging runs used an OpenVINO CPU reference. The final check uses the original PyTorch model to catch changes introduced during conversion. These checks measure numerical agreement. Determining detection accuracy would require a trained checkpoint and labeled images.
