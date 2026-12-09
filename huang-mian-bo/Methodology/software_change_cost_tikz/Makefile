.DEFAULT_GOAL := all

XELATEX   ?= xelatex
BUILD_DIR := build
TARGET    := software_change_cost
SOURCE    := main.tex
PDF       := $(BUILD_DIR)/$(TARGET).pdf

.PHONY: all clean help

all: $(PDF)

$(PDF): $(SOURCE) Makefile | $(BUILD_DIR)
	$(XELATEX) -interaction=nonstopmode -halt-on-error -file-line-error \
		-output-directory=$(BUILD_DIR) -jobname=$(TARGET) $(SOURCE)

$(BUILD_DIR):
	mkdir -p $@

clean:
	rm -rf $(BUILD_DIR)

help:
	@printf '%s\n' 'make       Build the color PDF (default)' \
		'make clean Remove generated files' \
		'make help  Show this help' \
		'Output: $(PDF)'
