Library Call
============

LIBSOL provides a dynamic library named "**lsol.dll**" on Windows or "**liblsol.so**" on Unix like systems.  Interfaces of the library are comprised of three parts: **initialization**, **training/testing**, and **finalization**.

## Initialization of IO

Initialization of IO means to create a data iterator. The API is:

```c++
void* lsol_CreateDataIter(int batch_size, int buf_size);
```
- **batch_size**: the number of data samples in each mini-batch while loading data;

- **buf_size**: number of mini-batches to cache while loading data.

With the created data iterator, users can load one or more data sequentially.  The API is:

```c++
void* lsol_LoadData(void* data_iter, const char* path, const char* format, int pass_num);
```

- ** data_iter**: the created data iterator;

- ** path**: path the training data;

- ** format**: format of the data ('svm', 'csv', 'bin', etc.);

- ** pass_num**: number of passes to go through the data.

**Note**: **lsol_LoadData** can be called multiple times to add multiple training data. The data will be processed sequentially as they are added to the data iterator. This is in accordance with the target of online learning, where the data distribution may change over time.

## Initialization of Model

Initialization of Model means to create a model instance. There are two ways: train from scratch and finetune from an existing model.

1. **Train from Scratch**

  Create a new clean model for training from scratch:
  ```c++
  void* lsol_CreateModel(const char* name, int class_num);
  ```


    - **name**: name of the algorithm to be used;

    - ** class_num**: number of classes to train.

2. **Finetune from Existing Model**


  Load an existing model for continuous training:

  ```c++
  void* lsol_RestorModel(const char* model_path);
  ```

    - **model_path**: path to existing model

3. **Set Model Parameter**

  ```c++
  	void* lsol_SetModelParameter(void* model, const char* param_name, const char* param_val);
  ```

    - **model**: the model instance;

    - **param_name**: name of the parameter ('loss', 'eta', etc.);

    - **param_val**: value string of the parameter.

3. **Get Model Parameter**

  ```c++
  	void* lsol_GetModelParameters(void* model, lsol_get_parameter_callback callback, void* user_context);
  ```

    - **model**: the model instance;

    - **callback**: callback function to handle the parameters;

    - **user_context**: flexible place to handle the parameter name and value

  ```c++
    typedef void (*lsol_get_parameter_callback)(void* user_context, const char* param_name, const char* param_val);;
  ```

    - **user_context**: flexible place to handle the parameter name and value

    - **param_name**: name of the parameter ('loss', 'eta', etc.);

    - **param_val**: value string of the parameter.

## Training & Testing

The API to train a model is:
```c++
void lsol_Train(void* model, void* data_iter);
```

- **model**: the model instance;

- **data_iter**: data iterator to be used for training.

The API to test a model is:

```c++
void lsol_Test(void* model, void* data_iter, const char* output_path);
```
- **model**: the trained model instance;

- ** data_iter**: data iterator to be used for testing.

- ** output_path**: path to save the predicted results, if no need to save, set to NULL.

The API to get the detailed prediction results of a model is:

```c++
int lsol_Predict(void* model, void* data_iter, lsol_predict_callback callback, void* user_context);
```
- **model** model to be tested
- ** data_iter** data iterator
- ** callback** callback to handle the predicted results
- ** user_context** flexible place to handle predicted results

- **return** number of samples processed

The callback is defined as:
```c++
typedef void (*lsol_predict_callback)(void* user_context, double label, double predict, int cls_num, float* scores);
```
- **user_context** flexible place to handle predicted results
- **label** groundtruth label
- **predict** predicted label
- **cls_num** number of classses
- **scores** predicted scores

## Finalization

Finalization is to release the initialized resources. The functions are:

```c++
void lsol_ReleaseDataIter(void** data_iter);
//save model to a file
void lsol_SaveModel(void* model, const char* model_path);
void lsol_ReleaseModel(void** model);
```

## Use Library on Windows Visual Studio

LIBSOL can only be linked as a dynamic library to support the reflection of class names to class constructors. It is named as "lsol.dll" on
Windows.  Interface of the library is in "**lsol/c_api.h**".  Suppose LIBSOL is installed into "**LIBSOL/dist**".  The following shows an example to link LIBSOL to another project in Visual Studio 2015.

1. Create an empty Win32 C/C++ project.

2. Add **include** path and **library** path to the created project. **Properties** -> **Select All Configurations** -> **VC++ Directories**.

3. Add link libraries to the project. **Linker** -> **Input** -> **add the library**. In **Release** mode, add **lsol.lib**. In **Debug** mode, add **lsold.lib**.

4. Test the program. Add a new source file and use the above APIs to test the library. The "**LIBSOL/tools/lsol_c.cc**" is a good example to use the Library Calls.


## Use Library on Linux/Unix

Suppose LIBSOL is installed into "**LIBSOL/dist**"}.  On linux, users need to set the include path, library link path, and linked libraries for "gcc/g++/clang/clang++" compilers.

1. Include path:

  ```bash
  -I <LIBSOL>/dist/include
  ```
  Then include "**lsol/c_api.h**" in your source files.

2. Link path and library

  ```bash
  -L <LIBSOL>/dist/bin -llsol
  ```
