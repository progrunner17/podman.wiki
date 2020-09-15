このリポジトリに関する個人的になメモ


- v2.0ブランチはv2.0.6より数コミット進んでいる
- v2.0ブランチはgithub.com/containers/libpodを使う
  - $GOPATH/src/github.com/containers/libpod で開発すること
  - podmanディレクトリを使ったらエラーになったため
  - どこかでgo modulesを使うようになっているはず
- 自分の開発はdevブランチ

## ディレクトリ構造
```
.
├── .copr/          # Fedora パッケージ関連
├── .github/        # github
├── cmd/podman/     # コマンドのエントリポイント等 
├── cni/            # /etc/cni/net.dに置く設定ファイル例と説明
├── completions/    # bashとzsh補完向け
├── contrib/        # いろいろあるがよくわからないpkgとの違いは？
├── dependencies/   # 依存パッケージの解析向けっぽい
├── docs/           # docks
├── hack/           # hack
├── libpod/         # podmanの本体
├── logo/           # logo
├── nix/            # NixOS向け
├── pkg/            # pkg contribとの違いは？
├── test/           # テスト関連 使い方は未調査
├── utils/  
├── vendor/
├── version/
├── API.md
├── CODE-OF-CONDUCT.md
├── CONTRIBUTING.md
├── Containerfile-nix
├── Dockerfile
├── Dockerfile.ubuntu
├── LICENSE
├── Makefile
├── OWNERS
├── README.md
├── RELEASE_NOTES.md
├── SECURITY.md
├── Vagrantfile
├── changelog.txt
├── commands-demo.md
├── commands.md
├── diff.patch
├── docker
├── go.mod
├── go.sum
├── install.md
├── mybuild.sh
├── rootless.md
├── seccomp.json
├── transfer.md
└── troubleshooting.md
```
### utilsの関数リスト
```
$ grep -r  "func" utils/ |sed -e 's/[ :]/\t/; s/(/ (/g; s/{$//;' -Ee 's/ +/:/g' |  column  -c 100 -x -t | sed 's/:/ /g'                                                                                                                                                               (git)-[dev]
utils/utils_supported.go  func RunUnderSystemdScope (pid int, slice string, unitName string) error 
utils/utils_supported.go  func newProp (name string, units interface{}) systemdDbus.Property 
utils/utils.go            func ExecCmd (name string, args ...string) (string, error) 
utils/utils.go            func ExecCmdWithStdStreams (stdin io.Reader, stdout, stderr io.Writer, env []string, name string, args ...string) error 
utils/utils.go            func CopyDetachable (dst io.Writer, src io.Reader, keys []byte) (written int64, err error) 
utils/utils.go            func UntarToFileSystem (dest string, tarball *os.File, options *archive.TarOptions) error 
utils/utils.go            func TarToFilesystem (source string, tarball *os.File) error 
utils/utils.go            func Tar (source string) (io.ReadCloser, error) 
utils/utils.go            func RemoveScientificNotationFromFloat (x float64) (float64, error) 
utils/utils_windows.go    func RunUnderSystemdScope (pid int, slice string, unitName string) error 
```