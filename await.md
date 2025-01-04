        retries = 0
        while retries < max_retries:
            try:
                await locator.wait_for(state=state, timeout=timeout)

                if await locator.is_enabled():
                    await locator.click()
                    break
