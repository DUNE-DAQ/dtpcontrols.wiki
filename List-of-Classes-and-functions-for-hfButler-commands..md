1. hfButler.py flx-0-p2-hf init ### reset and initialise ####

> * ControlNode::SoftReset - **Status - complete/not-tested.**
> * ControlNode::MasetReset - **Status - complete/not-tested.**

2. hfButler.py flx-0-p2-hf cr-if --on --drop-empty ### enables cr-if and empty packet suppresion ###

> * CentralRouterInterfaceNode::EnableRouterInterface - **Status - complete/not-tested**
> * CentralRouterInterfaceNode::DropEmpty - **Status - complete/not-tested**

3. hfButler.py flx-0-p2-hf flowmaster --src-sel gbt --sink-sel hits ### sets data router input to GBT source and sink to hitfinder output ###

> * FlowMasterNode::SourceSelect - **Status - complete/not-tested**
> * FlowMasterNode::SinkSelect - **Status - complete/not-tested**

4. hfButler.py flx-0-p2-hf link hitfinder -t 20 ### hitfinder threshold to 20 ###

> * StreamProcessorNode::SetThreshold - **Status - complete/not-tested**
> * StreamProcessorArrayNode::StreamSelect - **Status - not-complete/not-tested**

5. hfButler.py flx-0-p2-hf link mask enable -c 1-63 ### this setting masks all but one wire per pipeline ###

> * StreamProcessorArrayNode::StreamSelect - **Status - not-complete/not-tested**
> * StreamProcessorArrayNode::MaskChannel00T031 - **Status - not-complete/not-tested**
> * StreamProcessorArrayNode::MaskChannel32T063 - **Status - not-complete/not-tested**

6. hfButler.py flx-0-p2-hf link config --dr-on --dpr-mux passthrough --drop-empty ### enable data router ###

> * DataReceptionNode::EnableDataReception - **Status - complete/not-tested**
> * DPRNode::MuxIn - **Status - not-complete/not-tested**
> * DPRNode::MuxOut - **Status - not-complete/not-tested**