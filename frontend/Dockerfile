# Use an official lightweight Node.js image
FROM node:20-alpine

# Enable corepack to use pnpm seamlessly
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable pnpm

# Set the working directory inside the container
WORKDIR /app

# Copy package.json and pnpm-lock.yaml (if it exists) to leverage Docker cache
COPY package.json pnpm-lock.yaml* ./

RUN pnpm config set ignore-scripts false

# Install dependencies using pnpm
RUN pnpm install

# Copy the rest of the Next.js frontend code into the container
COPY . .

# Expose the port Next.js uses
EXPOSE 3000

# Start the Next.js development server
CMD ["pnpm", "run", "dev"]