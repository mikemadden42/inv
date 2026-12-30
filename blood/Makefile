.PHONY: all test check lint clean

all: inv

inv: main.blood darwin.blood linux.blood package.blood
	blood build -o inv

test: inv
	blood test
	./inv | grep -q '^system hostname: '
	bash -o pipefail -c './inv | head -1 > /dev/null'

check:
	blood check
	blood lint

clean:
	rm -f inv
