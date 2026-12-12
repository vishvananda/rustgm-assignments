include ../scripts/student-assignment.mk

test: test-hosted
.PHONY: test-hosted
ifeq ($(origin RUSTGM_TEST_APP),file)
test-hosted: all
endif
test-hosted:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa43-hosted-async -- $(PYTHON) "$(ROOT)/scripts/check_pa43_hosted.py" --out "$(or $(RUSTGM_CHECK_OUT),$(ROOT)/obj/pa43-hosted-async/$$(date +%s%N))" --app "$(abspath $(RUSTGM_TEST_APP))"
