NASBench is a built-in problem based on [NAS-Bench-101: Towards Reproducible Neural Architecture Search](https://arxiv.org/abs/1902.09635). The official Python implementation of NAS-Bench-101 can be found [here](https://github.com/automl/nas_benchmarks).

[WIP] How to use NASBench problem
===========================

```console
$ wget https://storage.googleapis.com/nasbench/nasbench_full.tfrecord
$ nasbench convert nasbench_full.tfrecord nasbench_full.bin
```