$baseUrl = "http://localhost:5294"
$testEndpoint = "/product?pageSize=10"
$fullUrl = $baseUrl + $testEndpoint;

$params = @{
    Uri = $fullUrl
    Headers = @{
        "Accept" = "application/json"
    }
}
$response = Invoke-WebRequest @params

$xPaginationHeader = $response.Headers["X-Pagination"]
$xPagination = $xPaginationHeader | ConvertFrom-Json 

$nextPageUrl = $baseUrl + $xPagination.NextPageUrl

$response = Invoke-WebRequest -Uri $nextPageUrl
$jsonContent = $response.Content | ConvertFrom-Json

$jsonContent | Format-Table -AutoSize | Out-String | Write-Host

