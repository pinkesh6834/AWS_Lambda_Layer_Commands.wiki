Aws Lambda Layer Commands
-

To Create Layer - 

dotnet lambda publish-layer TestLambdaLayer -sb awslambdalayertest --region us-west-2 --layer-type runtime-package-store --package-manifest manifest.xml

To Attach Layer - 

dotnet lambda deploy-function TestLambdaLayerFunction_1 --function-layers arn:aws:lambda:us-west-2:008206421859:layer:TestLambdaLayer:1 -sb awslambdalayertest