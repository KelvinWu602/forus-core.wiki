This is implementation documentation of Forus Core.

* func main()
* type Node struct
* func (node Node) New(configFile string) error
* func (node Node) Publish(key Key, message []byte) error
* func (node Node) Read(key Key) []byte, error
* func (node Node) GetPaths() []PathProfile
* func (node Node) VerifyCover(IPv4) bool
* func (node Node) AddProxyRole() bool, error
* func (node Node) AddCover(coverIP IPv4, treeUUID uint128, secret SymmetricKey) bool
* func (node Node) DeleteCover(coverIP IPv4)
* func (node Node) Forward(key Key, message []byte) error
* func (node Node) GenerateSymmetricKey(source KeyExchange) KeyExchange, SymmetricKey
* type PathProfile struct
* type CoverNodeProfile

