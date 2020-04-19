NASBench is a built-in problem based on [NAS-Bench-101: Towards Reproducible Neural Architecture Search](https://arxiv.org/abs/1902.09635). The official Python implementation of NAS-Bench-101 can be found [here](https://github.com/automl/nas_benchmarks).

How to setup the dataset file for NASBench problem
==================================================

```console
// Download dataset file.
$ curl -L $(kurobako dataset nasbench url) -o nasbench_full.tfrecord

// Convert the TFRecord format file to the binary file that can be loaded by kurobako.
$ kurobako dataset nasbench convert nasbench_full.tfrecord nasbench_full.bin

// Create a NASBench problem recipe.
$ kurobako problem nasbench nasbench_full.bin
```