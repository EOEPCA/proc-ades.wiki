## Stage-in

Staging in the data is the first step in the data processing. Data is pulled from available sources, such as resource catalogues.
Once the data is pulled, it then enters the data preparation stage. Data preparation, often referred to as “pre-processing” is the stage at which raw data is cleaned up and organized for the following stage of data processing. During preparation, raw data is diligently checked for any errors, formatted and standardized in a way to be easily used during the processing phase.
In the Ades, the data stage in and data preparation phase can be setup in a cwl which will be concatenated to the main processing cwl.

Following is an example of a stage-in setup which uses a tool called Stars: [**Spatio Temporal Asset Router Services (STARS)**](https://github.com/Terradue/Stars).


    cwlVersion: v1.0
    baseCommand: Stars
    doc: "Run Stars for staging input data"
    class: CommandLineTool
    hints:
      DockerRequirement:
        dockerPull: terradue/stars:1.0.0-beta.11
    id: stars
    arguments:
    - copy
    - -v
    - -rel
    - -r
    - '4'
    - -o
    - ./
    - --harvest
    inputs:
      ADES_STAGEIN_AWS_SERVICEURL:
        type: string?
      ADES_STAGEIN_AWS_ACCESS_KEY_ID:
        type: string?
      ADES_STAGEIN_AWS_SECRET_ACCESS_KEY:
        type: string?
    outputs: {}
    requirements:
      EnvVarRequirement:
        envDef:
          PATH: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
          # AWS__Profile: $(inputs.aws_profile)
          # AWS__ProfilesLocation: $(inputs.aws_profiles_location.path)
          AWS__ServiceURL: $(inputs.ADES_STAGEIN_AWS_SERVICEURL)
          AWS_ACCESS_KEY_ID: $(inputs.ADES_STAGEIN_AWS_ACCESS_KEY_ID)
          AWS_SECRET_ACCESS_KEY: $(inputs.ADES_STAGEIN_AWS_SECRET_ACCESS_KEY)
      ResourceRequirement: {}



In this example the copy operation of the *Stars* command is responbible of downloading the data and converting it into a (STAC) item. 

The STAC specification provides a common language to describe a range of geospatial information, so it can more easily be indexed and discovered. A 'spatiotemporal asset' is any file that represents information about the earth captured in a certain space and time. 

For further information please refer to the [STAC Specification](https://stacspec.org/#core) documentation.


## Stage-out

The final step of data processing is stage-out. After all of the data is processed, it is then prepared to be stored.
During preparation, the processed data is diligently checked for any errors, formatted and standardized in a way to be easily used in the future using common specifications, such as STAC. Once the preparation is over, the data can be stored.
Just like for the stage-in phase, the preparation and storage operations can be setup using a cwl which will be concatenated to the main processing cwl.
Following is an example of a stage-out setup which uses the tool Stars.

    cwlVersion: v1.0
    baseCommand: Stars
    doc: "Run Stars for staging results"
    class: CommandLineTool
    hints:
      DockerRequirement:
        dockerPull: terradue/stars:1.0.0-beta.11
    id: stars
    arguments:
      - copy
      - -v
      - -r
      - '4'
      - -o
      - $( inputs.ADES_STAGEOUT_OUTPUT + "/" + inputs.process )
      - -res
      - $( inputs.process + ".res" )
      - valueFrom: |
          ${
              if( !Array.isArray(inputs.wf_outputs) )
              {
                  return inputs.wf_outputs.path + "/catalog.json";
              }
              var args=[];
              for (var i = 0; i < inputs.wf_outputs.length; i++)
              {
                  args.push(inputs.wf_outputs[i].path + "/catalog.json");
              }
              return args;
          }
    inputs:
      ADES_STAGEOUT_AWS_PROFILE:
        type: string?
      ADES_STAGEOUT_AWS_SERVICEURL:
        type: string?
      ADES_STAGEOUT_AWS_ACCESS_KEY_ID:
        type: string?
      ADES_STAGEOUT_AWS_SECRET_ACCESS_KEY:
        type: string?
      aws_profiles_location:
        type: File?
      ADES_STAGEOUT_OUTPUT:
        type: string?
      ADES_STAGEOUT_AWS_REGION:
        type: string?
      process:
        type: string?
    outputs:
      s3_catalog_output:
        outputBinding:
          outputEval: ${  return inputs.ADES_STAGEOUT_OUTPUT + "/" + inputs.process + "/catalog.json"; }
        type: string
    requirements:
      InlineJavascriptRequirement: {}
      EnvVarRequirement:
        envDef:
          PATH: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
          AWS__ServiceURL: $(inputs.ADES_STAGEOUT_AWS_SERVICEURL)
          AWS__SignatureVersion: "2"
          AWS_ACCESS_KEY_ID: $(inputs.ADES_STAGEOUT_AWS_ACCESS_KEY_ID)
          AWS_SECRET_ACCESS_KEY: $(inputs.ADES_STAGEOUT_AWS_SECRET_ACCESS_KEY)
          # uncomment if you need the S3 region
          #AWS__Region: $(inputs.ADES_STAGEOUT_AWS_REGION)
          #AWS__AuthenticationRegion: $(inputs.ADES_STAGEOUT_AWS_REGION)
          # uncomment if you need profiles
          # AWS__Profile: $(inputs.ADES_STAGEOUT_AWS_PROFILE)
          # AWS__ProfilesLocation: $(inputs.aws_profiles_location.path)
      ResourceRequirement: {}

In this example the copy operation of the Stars command is responbible of converting the processed data into a STAC item and store it in an S3 oject storage.

### Stars Command Line Tools

The Stars tool used in the above stage-in and stage-out examples provides a set of services for common operations with catalogs such as:

- Listing crawls the tree of an input catalog
- Copying replicates the tree of items and assets from the tree of an input catalog

For the stage-in and stage-out cwls the Copy service is used.<br>Following is the Copy Usage:

    Stars/1.0.0-beta.11
    Copy the tree of resources and assets by routing from the input catalog

    Usage: Stars copy [options] <Inputs>

    Arguments:
    Inputs                            

    Options:
    -r|--recursivity                  Resource recursivity depth routing
    -sa|--skip-assets                 Do not copy assets
    -o|--output                       Output Url (Default to current dir)
    -ao|--allow-ordering              Allow ordering assets
    -xa|--extract-archive             Extract archive files (default to true)
    --stop-on-error                   Stop on Error (copy) (default to false)
    -si|--supplier-included           Supplier to include for the data supply (default to all registered)
    -se|--supplier-excluded           Supplier to exclude for the data supply (default to none)
    -ac|--append-catalog              Append to existing catalog if one is found
    -da|--delete-archives             Delete archives from the catalog when inflated
    -rel|--relative                   Make all links relative (and self links removed)
    -h|--harvest                      Make the assets harvesting if missing metadata
    -aa|--absolute-assets             Make the assets urls absolute
    -res|--result-file                Write the copy result in a file
    -af|--asset-filter                Asset filters to match to be included in the copy (default to all)
    --empty                           Empty argument
    -v|--verbose                      Verbose
    -conf|--config-file               Config file to use
    -k|--skip-certificate-validation  Skip SSL certificate verfification for endpoints
    -?|--help                         Show help information


## Setup
The stage-in and stage-out CWL can be setup in the helm chart values of the ADES with the following properties:

| Parameter |Description |
| ------------------------------------- | --------------------------------------- 
| workflowExecutor.main.cwl             | Main CWL workflow used by [`cwl-wrapper`](https://github.com/EOEPCA/cwl-wrapper)|
| workflowExecutor.stagein.cwl          | Stage-in CWL workflow                                                           |
| workflowExecutor.stageout.cwl         | Stage-out CWL workflow               
| workflowExecutor.rulez.cwl  | Data structure for defining the CWL parameter used by [`cwl-wrapper`](https://github.com/EOEPCA/cwl-wrapper)|

# Custom stage-in and stage-out

To implement custom stage-in and stage-out cwls and simulate the wrapped application package will produce to run the workflow, we higly recommend to use the CWL Wrapper tool.

## CWL-Wrapper

CWL Wrapper is a library used by the Ades to wrap together all the phases of the processing in a single CWL. 
It can also be used as a standalone CLI tool for development, testing and validation purposes.

The CWL wrapper tool takes as input 4 cwls: 
 - `--maincwl`: defines the template of the overall worlflow
 - `--rulez`: defines the rules that establish connections and conventions with the user cwl
 - `--stagein`: data stage-in phase
 - `--stageout`: data stage-out phase
 - `app.cwl`: data processing phase

## Prerequisites

In order to install and use the cwl-wrapper tool, first install these other tools:
- python
- conda
- cwl-tool
- wget

## Get Started


- Install the cwl-wrapper tool using conda
```
conda install -c eoepca cwl-wrapper
```
- For this tutorial we will use the [s-expression](https://github.com/EOEPCA/app-s-expression) app.<br/>To download the application package run the following wget command:
```
wget https://raw.githubusercontent.com/EOEPCA/app-s-expression/main/app-s-expression.dev.0.0.2.cwl
```
- To generate a new application package from the s-expression app wich includes the default stage-in and stage-out phases, run the following command:
```
cwl-wrapper app-s-expression.dev.0.0.2.cwl
```
The output of this command should be the following:
```
$graph:
- class: Workflow
  doc: Main stage manager
  id: main
  inputs:
    cbn:
      doc: Common band name
      id: cbn
      label: Common band name
      type: string
    input_reference:
      doc: Input product reference
      id: input_reference
      label: Input product reference
      type: string
    job:
      doc: the job doc
      label: the job doc
      type: string
    outputfile:
      doc: the outputfile doc
      label: the outputfile doc
      type: string
    s_expression:
      doc: s expression
      id: s_expression
      label: s expression
      type: string
    store_apikey:
      doc: the store_apikey doc
      label: the store_apikey doc
      type: string
    store_host:
      doc: the store_host doc
      label: the store_host doc
      type: string
    store_username:
      doc: the store_username doc
      label: the store_username doc
      type: string
  label: macro-cwl
  outputs:
    wf_outputs:
      outputSource:
      - node_stage_out/wf_outputs_out
      type: Directory
  requirements:
    ScatterFeatureRequirement: {}
    SubworkflowFeatureRequirement: {}
  steps:
    node_stage_in:
      in:
        input: input_reference
      out:
      - input_reference_out
      run:
        arguments:
        - position: 1
          prefix: -t
          valueFrom: ./
        baseCommand: stage-in
        class: CommandLineTool
        hints:
          DockerRequirement:
            dockerPull: eoepca/stage-in:0.2
        id: stagein
        inputs:
          input:
            inputBinding:
              position: 2
            type: string
        outputs:
          input_reference_out:
            outputBinding:
              glob: .
            type: Directory
        requirements:
          EnvVarRequirement:
            envDef:
              PATH: /opt/anaconda/envs/env_stagein/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
          ResourceRequirement: {}
    node_stage_out:
      in:
        job: job
        outputfile: outputfile
        store_apikey: store_apikey
        store_host: store_host
        store_username: store_username
        wf_outputs: on_stage/wf_outputs
      out:
      - wf_outputs_out
      run:
        baseCommand: stage-out
        class: CommandLineTool
        hints:
          DockerRequirement:
            dockerPull: eoepca/stage-out:0.2
        inputs:
          job:
            doc: the job doc
            inputBinding:
              position: 1
              prefix: --job
            label: the job doc
            type: string
          outputfile:
            doc: the outputfile doc
            inputBinding:
              position: 5
              prefix: --outputfile
            label: the outputfile doc
            type: string
          store_apikey:
            doc: the store_apikey doc
            inputBinding:
              position: 4
              prefix: --store-apikey
            label: the store_apikey doc
            type: string
          store_host:
            doc: the store_host doc
            inputBinding:
              position: 2
              prefix: --store-host
            label: the store_host doc
            type: string
          store_username:
            doc: the store_username doc
            inputBinding:
              position: 3
              prefix: --store-username
            label: the store_username doc
            type: string
          wf_outputs:
            type: Directory
        outputs:
          wf_outputs_out:
            outputBinding:
              glob: .
            type: Directory
        requirements:
          EnvVarRequirement:
            envDef:
              PATH: /opt/anaconda/envs/env_stageout/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
          ResourceRequirement: {}
    on_stage:
      in:
        cbn: cbn
        input_reference: node_stage_in/input_reference_out
        s_expression: s_expression
      out:
      - wf_outputs
      run: '#s-expression'
- baseCommand: s-expression
  class: CommandLineTool
  hints:
    DockerRequirement:
      dockerPull: eoepca/s-expression:dev0.0.2
  id: clt
  inputs:
    cbn:
      inputBinding:
        position: 3
        prefix: --cbn
      type: string
    input_reference:
      inputBinding:
        position: 1
        prefix: --input_reference
      type: Directory
    s_expression:
      inputBinding:
        position: 2
        prefix: --s-expression
      type: string
  outputs:
    results:
      outputBinding:
        glob: .
      type: Directory
  requirements:
    EnvVarRequirement:
      envDef:
        PATH: /srv/conda/envs/env_app_snuggs/bin:/srv/conda/envs/env_app_snuggs/bin:/srv/conda/bin:/srv/conda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
    ResourceRequirement: {}
- class: Workflow
  doc: Applies s expressions to EO acquisitions
  id: s-expression
  inputs:
    cbn:
      doc: Common band name
      label: Common band name
      type: string
    input_reference:
      doc: Input product reference
      label: Input product reference
      type: Directory
    s_expression:
      doc: s expression
      label: s expression
      type: string
  label: s expressions
  outputs:
  - id: wf_outputs
    outputSource:
    - step_1/results
    type: Directory
  steps:
    step_1:
      in:
        cbn: cbn
        input_reference: input_reference
        s_expression: s_expression
      out:
      - results
      run: '#clt'
$namespaces:
  s: https://schema.org/
cwlVersion: v1.0
s:softwareVersion: 0.0.2
schemas:
- http://schema.org/version/9.0/schemaorg-current-http.rdf
```

- The above CWL is the application package that the ADES would produce and execute with the app s-expression and the default stage-in and stage-out cwls.
To validate and test the generated application package on your local machine, run the following commands:

  - save the generated application package on a file called `wrapped_s-expression.cwl'
  ```
  cwl-wrapper app-s-expression.dev.0.0.2.cwl > wrapped_s-expression.cwl
  ```
  - validate the cwl using the cwltool
  ```
    cwltool --validate wrapped_s-expression.cwl
  ```
  The output should look like this:
  ```
    INFO /home/test/.local/bin/cwltool 3.1.20211104071347
    INFO Resolved 'wrapped_s-expression.cwl' to 'file:///home/test/wrapped_s-expression.cwl'
    wrapped_s-expression.cwl is valid CWL.
  ```


## rules.cwl

The `rules.cwl` file defines the configurations the cwl wrapper uses to generate the wrapped cwl.
The files is composed of 5 main sections: `rulez`, `parser`, `onstage`, `output` and `cwl`.


```yaml
rulez:
  version: 1
```
`rulez -> version` defines the Rules version. Currently only version 1 is managed  

---

```yaml
parser:
  driver: cwl
```

`parser -> driver` defines the type of objects to be parsed

---

```yaml
onstage:
  driver: cwl

  stage_in:
    connection_node: node_stage_in
    if_scatter:
      scatterMethod: dotproduct

  on_stage:
    connection_node: on_stage

  stage_out:
    connection_node: node_stage_out
```

The `onstage` configuration is applied to the `maincwl.yaml` file 

`onstage -> driver` defines the driver to use during the translation. In the example above, the the `CWL` format is used.

`onstage -> stage_in` 

`onstage -> stage_in -> connection_node` defines the anchor node name for `stage-in` start. If the node does not exist, the parser creates it.

`onstage -> stage_in -> if_scatter` defines the conditions for `scatter` methods

`onstage -> stage_in -> if_scatter -> scatterMethod` is the method to use for scatter feature

`onstage -> on_stage`

`onstage -> on_stage -> connection_node`  defines the anchor node name for `user node`. If the node does not exist, the parser creates it.

`onstage -> stage_out -> connection_node` defines the anchor node name for `stage-out` start. If the node does not exist, the parser creates it.

The `stage_in`, `stage_out` and `on-stage` nodes can be customized by the user. 

The Parser uses the node name as an anchor to start the phase.

---
## main.cwl
Following is an example of a [base template](assets/maincwl.yaml) 

```yaml
class: Workflow
doc: Main stage manager
id: stage-manager
label: theStage
inputs: []
outputs: {}

requirements:
  SubworkflowFeatureRequirement: {}
  ScatterFeatureRequirement: {}
```

---

```yaml
output:
  driver: cwl
  name: '-'
  type: $graph
```

`output -> driver` defines the output driver, currently is defined only 'CWL' driver

`output -> name` this parameter is deprecated

`output -> type` defines the type of output

* `$graph` if driver is `CWL` the output will be in one file using 
[`$graph` entry point](https://www.commonwl.org/v1.1/SchemaSalad.html#Document_graph)

Driver `CWL` needs the [templates to define the types](assets/rules.yaml#L35-L75): 

```yaml
  GlobalInput:
    Directory: string
    Directory[]: string[]
```

defines the rules to replace the elements from user type to WPS type.   
example:
[user workflow](assets/vegetation.cwl#L40-L47) changes in 

* [workflow input](assets/vegetation.wf.yaml#L11-L16)
* [on-stage-parameters-in](assets/vegetation.wf.yaml#L188-L189)

---

```yaml
  stage_in:
    Directory:
      type: string
      inputBinding:
        position: 2

    Directory[]:
      type: string[]
      inputBinding:
        position: 2
```

are the templates to link the user inputs
example
* [node_stage_in->input_reference](assets/vegetation.wf.yaml#L70-L73)
* [node_stage_in_1->input_reference2](assets/vegetation.wf.yaml#L103-L106)

---

```yaml
  stage_out:
    Directory:
      type: Directory
      inputBinding:
        position: 6

    Directory[]:
      type: Directory[]
      inputBinding:
        position: 6
```

defines the template of [stage-output](assets/vegetation.wf.yaml#L171-L174) 
and depends from the user output type 

```yaml
rulez:
  version: 1
```

`rulez -> version` defines the Rules version. Currently only version 1 is managed  

```yaml
parser:
  driver: cwl
```

`parser -> driver` defines the type of objects to be parsed

---

```yaml
onstage:
  driver: cwl

  stage_in:
    connection_node: node_stage_in
    if_scatter:
      scatterMethod: dotproduct

  on_stage:
    connection_node: on_stage

  stage_out:
    connection_node: node_stage_out
```

The `onstage` configuration is applied to `maincwl.yaml` file 

`onstage -> driver` defines the driver to use during the translation: The result must be a `CWL` format

`onstage -> stage_in` 

`onstage -> stage_in -> connection_node` defines the anchor node name for `stage-in` start. If the node does not exist, the parser creates it.

`onstage -> stage_in -> if_scatter` defines the conditions for `scatter` methods

`onstage -> stage_in -> if_scatter -> scatterMethod` is the method to use for scatter feature

`onstage -> on_stage`

`onstage -> on_stage -> connection_node`  defines the anchor node name for `user node`. If the node does not exist, the parser creates it.

`onstage -> stage_out -> connection_node` defines the anchor node name for `stage-out` start. If the node does not exist, the parser creates it.

The `stage_in`, `stage_out` and `on-stage` nodes can be customized by user. 

The Parser uses the node name as an anchor to start the phase.  

